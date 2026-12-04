<template>
  <ArtPermissionGuard permission="WmsStockOperation:View" resource-name="库存作业">
    <div class="business-workspace-page art-full-height min-w-0">
      <BusinessWorkspaceHeader
        eyebrow="WAREHOUSE TRANSACTIONS"
        title="库存作业"
        description="办理采购、生产和其他入库，销售与工单发料出库，以及仓库和库位间直接调拨。每笔作业同步生成库存流水。"
        icon="ri:swap-box-line"
        density="compact"
        :tags="[
          { label: '批次记账', type: 'primary' },
          { label: '项目施工号隔离', type: 'success' },
          { label: '序列号逐件核对', type: 'info' }
        ]"
      />
      <ElAlert v-if="loadError" type="warning" :closable="false" show-icon>
        作业基础数据加载失败，请重试后再办理。
        <ElButton link type="primary" @click="retryOptions">重新加载</ElButton>
      </ElAlert>
      <ElAlert v-if="requestedShippingNoticeUnavailable" type="warning" :closable="false" show-icon>
        当前仓库所属租户没有这张待出库发货通知单，请选择匹配的仓库，或检查 SCM 单据状态。
      </ElAlert>
      <div class="grid min-w-0 gap-4 xl:grid-cols-[minmax(0,1fr)_300px]">
        <ArtSectionCard
          title="登记库存业务"
          subtitle="先确定作业类型和仓库，再填写单据信息或选择来源库存。"
        >
          <div class="space-y-4">
            <form
              class="rounded-xl border border-[var(--el-border-color-light)] bg-[var(--el-fill-color-lighter)] p-3 sm:p-4"
              @submit.prevent="applyScan"
            >
              <div class="mb-2 flex items-center gap-2 text-sm font-semibold">
                <ArtSvgIcon icon="ri:qr-scan-2-line" class="text-[var(--el-color-primary)]" />
                PDA 扫码录入
              </div>
              <p class="mb-3 text-xs leading-5 text-[var(--el-text-color-secondary)]">
                扫码枪回车或手动输入。入库识别批号 /
                SN；出库和领料先选仓库，再识别批号，选中批次后可逐件扫 SN。
              </p>
              <div class="flex flex-col gap-2 sm:flex-row">
                <ElInput
                  v-model="scanText"
                  aria-label="批号或序列号扫码内容"
                  autocomplete="off"
                  clearable
                  placeholder="扫描批号或序列号"
                  class="min-w-0 flex-1"
                />
                <ElButton
                  native-type="submit"
                  type="primary"
                  plain
                  :loading="scanning"
                  :disabled="!selectedWarehouse || !scanText.trim()"
                >
                  识别并带入
                </ElButton>
              </div>
              <p class="mt-2 text-xs text-[var(--el-text-color-secondary)]">
                当前归属：{{ scanScopeLabel }}
              </p>
            </form>
            <ArtForm
              ref="formRef"
              v-model="form"
              :items="formItems"
              :rules="rules"
              :span="12"
              :gutter="20"
              label-position="top"
              root-class="wms-stock-operation-form"
            >
              <template #binId>
                <WmsBinPicker
                  v-model="form.binId"
                  :bins="sourceBins"
                  :warehouse-id="form.warehouseId"
                  :material-id="form.materialId"
                  :quantity="form.quantity"
                  :area-sqm="form.areaSqm"
                  :enabled="Boolean(selectedWarehouse?.enableLocations)"
                  :serial-managed="materialSerialEnabled"
                  :disabled="loadError || materialControlLoading || materialControlError"
                  @bins-loaded="sourceBins = $event"
                />
              </template>
              <template #materialId v-if="form.movementType !== 'production_in'">
                <ArtMaterialSelect
                  :model-value="form.materialId || undefined"
                  :api-fn="materialApi"
                  :selected-data="selectedMaterial"
                  :disabled="!selectedWarehouse"
                  title="选择入库物料"
                  subtitle="按当前仓库所属租户筛选已启用物料"
                  @update:model-value="form.materialId = $event || null"
                  @update:selected-data="selectedMaterial = $event"
                />
                <div
                  v-if="materialControlLoading || materialControlError"
                  ref="materialControlFeedbackRef"
                  class="mt-2 w-full"
                >
                  <p
                    v-if="materialControlLoading"
                    role="status"
                    class="w-full text-sm text-[var(--el-text-color-secondary)]"
                  >
                    正在读取物料库存规则，请稍候。
                  </p>
                  <ElAlert v-if="materialControlError" type="warning" :closable="false" show-icon>
                    当前物料的库存规则加载失败，请重试后再办理。
                    <ElButton
                      link
                      type="primary"
                      :loading="materialControlLoading"
                      @click="loadMaterialControl"
                    >
                      重新加载物料规则
                    </ElButton>
                  </ElAlert>
                </div>
              </template>
            </ArtForm>
            <ElAlert
              v-if="form.movementType === 'transfer'"
              type="info"
              :closable="false"
              show-icon
            >
              直接调拨仅在同一仓库内调整库存组织或库位；异地仓库请使用分步调拨，追踪调出、在途与收货。
            </ElAlert>
            <ElAlert
              v-if="form.movementType === 'sales_out' && selectedShippingNotice"
              type="info"
              :closable="false"
              show-icon
            >
              发货归属：{{ shippingScopeLabel }}。来源批次须与发货物料行及归属一致。
            </ElAlert>
            <ElAlert v-if="selectedBatch && !isInbound" type="info" :closable="false" show-icon>
              来源：{{ selectedBatch.material?.materialName }} · {{ selectedBatch.batchNo }} ·
              {{ sourceProjectName
              }}{{ selectedBatch.constructionNo ? ` / ${selectedBatch.constructionNo}` : '' }} ·
              在库
              {{
                selectedBatch.quantity
              }}。出库和调拨保持原项目归属；项目变更请使用即时库存的项目调拨单。
            </ElAlert>
            <ElAlert v-if="serialLoadError" type="error" :closable="false" show-icon>
              序列号加载失败，请重新加载后再提交。
              <ElButton link type="primary" :loading="serialLoading" @click="loadSourceSerials"
                >重新加载序列号</ElButton
              >
            </ElAlert>
            <ElAlert
              v-if="
                form.movementType === 'sales_out' &&
                selectedShippingNotice?.projectId &&
                !shippingConstructionNo
              "
              type="warning"
              :closable="false"
              show-icon
            >
              该项目发货通知单缺少施工号。请先在 SCM 补齐施工号，再办理出库。
            </ElAlert>
            <div
              class="flex flex-wrap items-center justify-end gap-3 border-t border-[var(--el-border-color-light)] pt-4"
            >
              <ElButton @click="resetForm">清空</ElButton>
              <ElButton
                v-auth="operationPermission"
                type="primary"
                :loading="submitting"
                :disabled="
                  loadError ||
                  !selectedWarehouse ||
                  serialLoadError ||
                  serialLoading ||
                  materialControlLoading ||
                  productionPackLoading ||
                  materialControlError
                "
                @click="submit"
              >
                确认记账
              </ElButton>
            </div>
          </div>
        </ArtSectionCard>
        <div class="min-w-0 space-y-4">
          <ArtSectionCard title="作业核对" subtitle="提交后数量和流水同时更新。">
            <ArtDescriptions :data="{}" :items="reviewItems" :columns="1" :label-width="80" />
          </ArtSectionCard>
          <ArtSectionCard title="后续查询" subtitle="记账结果可从以下页面核对。">
            <div class="flex flex-wrap gap-2">
              <ElButton class="ml-0!" :tag="RouterLink" to="/wms/inventory-trace/stock"
                >即时库存</ElButton
              >
              <ElButton class="ml-0!" :tag="RouterLink" to="/wms/inventory-trace/inventory-ledger"
                >库存流水</ElButton
              >
              <ElButton class="ml-0!" :tag="RouterLink" to="/wms/inventory-trace/serial-trace"
                >序列号追溯</ElButton
              >
            </div>
          </ArtSectionCard>
        </div>
      </div>
    </div>
  </ArtPermissionGuard>
</template>

<script setup lang="ts">
  import { validateArtFormForSubmit } from '@/utils/form/validate-art-form'
  import { RouterLink } from 'vue-router'
  import TreeUtils from '@/utils/tree'
  import { buildOrganizationSelectTree } from '@/utils/organization-options'
  import { ElMessage } from 'element-plus'
  import { omit } from 'lodash-es'
  import ArtPermissionGuard from '@/components/core/feedback/art-permission-guard/index.vue'
  import BusinessWorkspaceHeader from '@/components/business/business-workspace-header/index.vue'
  import ArtSectionCard from '@/components/core/surfaces/art-section-card/index.vue'
  import ArtDescriptions from '@/components/core/base/art-descriptions/index.vue'
  import type { ArtDescriptionItem } from '@/components/core/base/art-descriptions/types'
  import ArtSvgIcon from '@/components/core/base/art-svg-icon/index.vue'
  import ArtForm, {
    type FormItem,
    type FormItemOption
  } from '@/components/core/forms/art-form/index.vue'
  import ArtMaterialSelect from '@/components/business/art-material-select/index.vue'
  import WmsBinPicker from '@wms/views/shared/wms-bin-picker.vue'
  import { normalizeNullableText } from '@/utils/form/normalize'
  import type { MaterialSelectRecord } from '@/components/business/art-material-select/types'
  import type {
    DataSelectFetchParams,
    DataSelectColumn,
    DataSelectRecord
  } from '@/components/core/forms/art-data-select/types'
  import { useUserStore } from '@/store/modules/user'
  import { useTenantScopeStore } from '@/store/modules/tenant-scope'
  import { isWmsBusinessTypeAvailable } from '@/utils/wms/business-type'
  import {
    fetchWmsBatchSerials,
    fetchWmsInitialDocumentTypes,
    fetchWmsInitialMenuId,
    fetchWmsInitialOptions,
    fetchWmsInventoryOrganizations,
    fetchWmsBins,
    fetchWmsMaterialControl,
    fetchWmsMaterialOptions,
    fetchWmsPackOptions,
    fetchWmsProjectSections,
    fetchWmsProjects,
    fetchWmsShippingNotices,
    fetchWmsStockPage,
    fetchWmsWarehouses,
    fetchWmsWorkOrderOptions,
    postWmsInventoryMovement,
    type WmsBatchSerial,
    type WmsBin,
    type WmsProject,
    type WmsProjectSection,
    type WmsPackPickerOption,
    type WmsShippingNotice,
    type WmsStockBatch,
    type WmsStockOperationInput,
    type WmsStockQuery,
    type WmsInitializationOption,
    type WmsInventoryOrganization,
    type WmsWarehouse,
    type WmsWorkOrderOption
  } from '@wms/api'

  defineOptions({ name: 'WmsStockOperation' })
  const route = useRoute()
  const requestedWorkOrderId = ref(
    typeof route.query.workOrderId === 'string' ? route.query.workOrderId : ''
  )
  const requestedShippingNoticeId = ref(
    typeof route.query.shippingNoticeId === 'string' ? route.query.shippingNoticeId : ''
  )
  const requestedShippingNoticeUnavailable = ref(false)
  const userStore = useUserStore()
  const { getDictMap } = storeToRefs(userStore)
  const { effectiveTenantId } = storeToRefs(useTenantScopeStore())
  void userStore.ensureDictLoaded('mdmInventoryMovementType')
  const formRef = ref<InstanceType<typeof ArtForm>>()
  const warehouses = ref<WmsWarehouse[]>([])
  const organizations = ref<WmsInventoryOrganization[]>([])
  const organizationTreeUtils = new TreeUtils({ parentKey: 'parentId' })
  const documentTypes = ref<WmsInitializationOption[]>([])
  const businessTypes = ref<WmsInitializationOption[]>([])
  const directTransferMenuId = ref('')
  const sourceBins = ref<WmsBin[]>([])
  const targetBins = ref<WmsBin[]>([])
  const projects = ref<WmsProject[]>([])
  const sections = ref<WmsProjectSection[]>([])
  const workOrders = ref<WmsWorkOrderOption[]>([])
  const packs = ref<WmsPackPickerOption[]>([])
  const shippingNotices = ref<WmsShippingNotice[]>([])
  const selectedMaterial = ref<MaterialSelectRecord[]>([])
  const selectedBatch = ref<(WmsStockBatch & { batchLabel: string }) | null>(null)
  const serials = ref<WmsBatchSerial[]>([])
  const serialLoadError = ref(false)
  const serialLoading = ref(false)
  let serialRequest = 0
  const loadError = ref(false)
  const submitting = ref(false)
  const scanning = ref(false)
  const scanText = ref('')
  const materialSerialEnabled = ref(false)
  const materialBatchEnabled = ref(false)
  const materialControlLoading = ref(false)
  const productionPackLoading = ref(false)
  const materialControlError = ref(false)
  const materialControlFeedbackRef = ref<HTMLElement | null>(null)
  type StockOperationForm = WmsStockOperationInput & {
    sourceProjectId?: string | null
    sourceConstructionNo?: string | null
  }
  const PUBLIC_SCOPE = '__public__'
  const form = ref<StockOperationForm>({ movementType: 'purchase_in', quantity: 1 })
  const availableOrganizations = computed(() =>
    organizations.value.filter(
      (row) =>
        Boolean(row.enabledOn && row.initializationClosedAt) &&
        row.tenantId === selectedWarehouse.value?.tenantId
    )
  )
  const availableBusinessTypes = computed(() =>
    businessTypes.value.filter((row) =>
      isWmsBusinessTypeAvailable(row, form.value.documentTypeId || '', directTransferMenuId.value)
    )
  )
  function onDocumentTypeChange(): void {
    if (!availableBusinessTypes.value.some((row) => row.id === form.value.businessTypeId))
      form.value.businessTypeId =
        availableBusinessTypes.value.find((row) => row.isDefault)?.id || null
  }
  const isInbound = computed(() => form.value.movementType.endsWith('_in'))
  const selectedWarehouse = computed(() =>
    warehouses.value.find((row) => row.id === form.value.warehouseId)
  )
  const targetWarehouse = computed(() =>
    warehouses.value.find((row) => row.id === form.value.targetWarehouseId)
  )
  const selectedShippingNotice = computed(() =>
    shippingNotices.value.find((row) => row.id === form.value.shippingNoticeId)
  )
  const selectedShippingLine = computed(() =>
    selectedShippingNotice.value?.lines.find((row) => row.lineId === form.value.shippingLineId)
  )
  const selectedProductionOrder = computed(() =>
    workOrders.value.find((row) => row.id === form.value.workOrderId)
  )
  const selectedPack = computed(() => packs.value.find((row) => row.id === form.value.packId))
  const selectedPackPieces = computed(
    () => selectedPack.value?.items.reduce((total, item) => total + Number(item.pieces), 0) || 0
  )
  const productionRemaining = computed(() =>
    selectedProductionOrder.value
      ? Math.max(
          0,
          (selectedProductionOrder.value.productionReportControl === 'strict'
            ? selectedProductionOrder.value.completedQuantity
            : selectedProductionOrder.value.orderQuantity) -
            selectedProductionOrder.value.warehousedQuantity
        )
      : 0
  )
  const shippingConstructionNo = computed(() =>
    normalizeNullableText(selectedShippingNotice.value?.details?.constructionNo)
  )
  const shippingScopeLabel = computed(() => {
    const projectId = selectedShippingNotice.value?.projectId
    if (!projectId) return '公共库存'
    const project = projects.value.find((row) => row.id === projectId)
    return `${project?.projectName || '项目库存'} / ${shippingConstructionNo.value || '施工号未填写'}`
  })
  const shippingRemaining = computed(() =>
    selectedShippingLine.value
      ? Math.max(
          0,
          selectedShippingLine.value.quantity - (selectedShippingLine.value.outboundQuantity || 0)
        )
      : 0
  )
  const sourceProjectName = computed(() =>
    selectedBatch.value?.projectId
      ? projects.value.find((row) => row.id === selectedBatch.value?.projectId)?.projectName ||
        '历史项目'
      : '公共库存'
  )
  const scopeLabel = computed(() => {
    if (!isInbound.value)
      return selectedBatch.value
        ? `${sourceProjectName.value}${selectedBatch.value.constructionNo ? ` / ${selectedBatch.value.constructionNo}` : ''}`
        : '随来源批次'
    const name = projects.value.find((row) => row.id === form.value.projectId)?.projectName
    return name
      ? `${name}${form.value.constructionNo ? ` / ${form.value.constructionNo}` : ''}`
      : '公共库存'
  })
  const scanScopeLabel = computed(() => {
    if (form.value.movementType === 'sales_out') return shippingScopeLabel.value
    if (form.value.movementType === 'production_in') {
      const order = selectedProductionOrder.value
      if (!order) return '选择 MES 工单后自动带入'
      const project = projects.value.find((row) => row.id === order.projectId)
      return project
        ? `${project.projectName} / ${order.constructionNo || '待选施工号'}`
        : '公共库存'
    }
    if (selectedBatch.value) return scopeLabel.value
    if (!isInbound.value && form.value.sourceProjectId) {
      if (form.value.sourceProjectId === PUBLIC_SCOPE) return '公共库存'
      const project = projects.value.find((row) => row.id === form.value.sourceProjectId)
      return `${project?.projectName || '项目库存'}${form.value.sourceConstructionNo ? ` / ${form.value.sourceConstructionNo}` : ''}`
    }
    return scopeLabel.value
  })
  const movementNames: Record<WmsStockOperationInput['movementType'], string> = {
    purchase_in: '采购入库',
    production_in: '生产入库',
    other_in: '其他入库',
    sales_out: '销售出库',
    other_out: '领料 / 其他出库',
    transfer: '直接调拨'
  }
  const movementOptions = computed(() => {
    const configured = getDictMap.value.mdmInventoryMovementType ?? []
    return configured.length
      ? configured
          .filter((item) => item.value in movementNames)
          .map((item) => ({
            ...item,
            label:
              item.label && item.label !== item.value
                ? item.label
                : movementNames[item.value as WmsStockOperationInput['movementType']]
          }))
      : Object.entries(movementNames).map(([value, label]) => ({ value, label }))
  })
  const movementLabel = computed(
    () =>
      movementOptions.value.find((item) => item.value === form.value.movementType)?.label ||
      '库存业务'
  )
  const reviewItems = computed<ArtDescriptionItem[]>(() => [
    { key: 'movementType', label: '作业类型', value: movementLabel.value },
    { key: 'warehouse', label: '仓库', value: selectedWarehouse.value?.warehouseName || '待选择' },
    { key: 'scope', label: '项目归属', value: scopeLabel.value },
    { key: 'quantity', label: '数量', value: form.value.quantity || '待填写' }
  ])
  const operationPermission = computed(() =>
    isInbound.value
      ? 'WmsStockOperation:Receive'
      : form.value.movementType === 'transfer'
        ? 'WmsStockOperation:Transfer'
        : 'WmsStockOperation:Issue'
  )
  const activeProjects = computed(() =>
    projects.value.filter(
      (row) =>
        row.tenantId === selectedWarehouse.value?.tenantId &&
        row.enabled &&
        !['closed', 'cancelled'].includes(row.projectStatus)
    )
  )
  const activeSections = computed(() =>
    sections.value.filter(
      (row) => row.projectId === form.value.projectId && row.status === 'active'
    )
  )
  const sourceSections = computed(() =>
    sections.value.filter(
      (row) => row.projectId === form.value.sourceProjectId && row.status === 'active'
    )
  )
  const batchColumns: DataSelectColumn[] = [
    { prop: 'batchLabel', label: '物料 / 批号', minWidth: 240 },
    { prop: 'constructionNo', label: '施工号', minWidth: 130 },
    { prop: 'quantity', label: '在库', width: 90, align: 'right' },
    { prop: 'binCode', label: '库位', minWidth: 100 }
  ]
  const formItems = computed<FormItem[]>(() => [
    {
      key: 'movementType',
      label: '作业类型',
      type: 'select',
      options: movementOptions.value,
      props: { onChange: onMovementTypeChange }
    },
    {
      key: 'referenceNo',
      label: form.value.movementType === 'sales_out' ? '发货通知单号' : '业务单号',
      type: 'input',
      props: {
        maxlength: 80,
        disabled: form.value.movementType === 'sales_out',
        placeholder:
          form.value.movementType === 'sales_out'
            ? '选择发货通知单后自动带入'
            : '采购、生产或内部业务单号'
      }
    },
    {
      key: 'warehouseId',
      label: isInbound.value ? '入库仓库' : '来源仓库',
      type: 'select',
      options: warehouses.value
        .filter(
          (row) =>
            row.status === 'enabled' &&
            (!effectiveTenantId.value || row.tenantId === effectiveTenantId.value)
        )
        .map((row) => ({ label: `${row.warehouseName} · ${row.warehouseCode}`, value: row.id })),
      props: { filterable: true, onChange: onWarehouseChange }
    },
    ...(form.value.movementType === 'transfer'
      ? [
          {
            key: 'documentTypeId',
            label: '单据类型',
            type: 'select' as const,
            options: documentTypes.value.map((row) => ({ label: row.name, value: row.id })),
            props: {
              filterable: true,
              disabled: !selectedWarehouse.value,
              placeholder: '选择直接调拨单类型',
              onChange: onDocumentTypeChange
            }
          },
          {
            key: 'businessTypeId',
            label: '业务类型',
            type: 'select' as const,
            options: availableBusinessTypes.value.map((row) => ({
              label: row.name,
              value: row.id
            })),
            props: {
              filterable: true,
              disabled: !form.value.documentTypeId,
              placeholder: '选择对应的业务类型'
            }
          }
        ]
      : []),
    ...(form.value.movementType === 'production_in'
      ? [
          {
            key: 'workOrderId',
            label: 'MES 工单',
            type: 'select' as const,
            options: workOrders.value
              .filter((row) => row.completedQuantity > row.warehousedQuantity)
              .map((row) => ({
                label: `${row.workOrderNo} · 待入库 ${row.completedQuantity - row.warehousedQuantity}`,
                value: row.id
              })),
            props: {
              filterable: true,
              remote: true,
              remoteMethod: searchWorkOrders,
              disabled: !selectedWarehouse.value,
              placeholder: '选择已报工且待入库的工单',
              onChange: onProductionOrderChange
            }
          }
        ]
      : []),
    ...(form.value.movementType === 'other_out'
      ? [
          {
            key: 'workOrderId',
            label: '关联工单',
            type: 'select' as const,
            options: workOrders.value.map((row) => ({
              label: `${row.workOrderNo}${row.constructionNo ? ` · ${row.constructionNo}` : ''}`,
              value: row.id
            })),
            props: {
              clearable: true,
              filterable: true,
              remote: true,
              remoteMethod: searchWorkOrders,
              placeholder: '领料时按工单号搜索',
              onChange: onIssueWorkOrderChange
            }
          }
        ]
      : []),
    ...(form.value.movementType === 'sales_out'
      ? [
          {
            key: 'shippingNoticeId',
            label: '发货通知单',
            type: 'select' as const,
            options: shippingNotices.value.map((row) => ({
              label: `${row.documentNo} · ${row.lines.length} 行物料`,
              value: row.id
            })),
            props: {
              filterable: true,
              disabled: !selectedWarehouse.value,
              placeholder: '选择 SCM 已提交通知单',
              onChange: onShippingNoticeChange
            }
          },
          {
            key: 'shippingLineId',
            label: '发货物料行',
            type: 'select' as const,
            options: (selectedShippingNotice.value?.lines || [])
              .filter((row) => row.quantity > (row.outboundQuantity || 0))
              .map((row) => ({
                label: `${row.materialDescription || row.materialCode} · 待出 ${row.quantity - (row.outboundQuantity || 0)}`,
                value: row.lineId
              })),
            props: {
              filterable: true,
              disabled: !selectedShippingNotice.value,
              placeholder: '选择待出库物料行',
              onChange: onShippingLineChange
            }
          }
        ]
      : []),
    ...(isInbound.value
      ? [
          {
            key: 'binId',
            label: '入库库位',
            type: 'slot' as const,
            help: '自动选位按物料、库区、容量、混放与 SN 约束推荐；也可手动选择。'
          },
          {
            key: 'materialId',
            label: '入库物料',
            type: form.value.movementType === 'production_in' ? 'text' : 'materialSelect',
            span: 24,
            props: {
              emptyText: '先选择已报工的 MES 工单',
              formatter: () =>
                selectedProductionOrder.value?.materialName || '先选择已报工的 MES 工单'
            }
          },
          {
            key: 'batchNo',
            label: '批号',
            type: 'input' as const,
            props: {
              maxlength: 80,
              disabled:
                materialBatchEnabled.value ||
                materialControlLoading.value ||
                materialControlError.value,
              placeholder: materialBatchEnabled.value
                ? '入库时按物料批号规则自动生成'
                : '可留空或手工填写批号'
            }
          },
          ...(form.value.movementType === 'production_in'
            ? [
                {
                  key: 'packId',
                  label: '待入库排包',
                  required: selectedProductionOrder.value?.finishedInboundMode === 'pack',
                  type: 'select' as const,
                  options: packs.value
                    .filter((row) => row.productionQuantity <= productionRemaining.value)
                    .map((row) => ({
                      label: `${row.packNo} · ${row.areaSqm.toFixed(2)} ㎡`,
                      value: row.id
                    })),
                  props: {
                    clearable: selectedProductionOrder.value?.finishedInboundMode !== 'pack',
                    filterable: true,
                    disabled:
                      !selectedProductionOrder.value ||
                      productionPackLoading.value ||
                      selectedProductionOrder.value.finishedInboundMode === 'order',
                    loading: productionPackLoading.value,
                    placeholder: productionPackLoading.value
                      ? '正在读取工单垛包'
                      : '选择已发布待入库包号',
                    onChange: onPackChange
                  },
                  help: '工单首次入库后固定模式；选包时按整包面积换算入库。'
                }
              ]
            : []),
          {
            key: 'projectId',
            label: '归属项目',
            type: 'select' as const,
            options: (form.value.movementType === 'production_in'
              ? projects.value
              : activeProjects.value
            )
              .filter((row) => row.tenantId === selectedWarehouse.value?.tenantId)
              .map((row) => ({
                label: `${row.projectName} · ${row.projectCode}`,
                value: row.id
              })),
            props: {
              clearable: true,
              filterable: true,
              disabled: form.value.movementType === 'production_in',
              placeholder: '留空为公共库存',
              onChange: () => {
                form.value.constructionNo = null
                form.value.workOrderId = null
              }
            }
          },
          {
            key: 'constructionNo',
            label: '施工号',
            type: 'select' as const,
            options: activeSections.value.map((row) => ({
              label: `${row.constructionNo} · ${row.sectionName}`,
              value: row.constructionNo
            })),
            props: {
              clearable: true,
              filterable: true,
              disabled: !form.value.projectId || form.value.movementType === 'production_in',
              placeholder: form.value.projectId ? '选择施工号' : '公共库存无施工号'
            }
          },
          {
            key: 'unitCost',
            label: '单位成本（元）',
            type: 'number' as const,
            props: { min: 0, precision: 4, class: 'w-full!' }
          },
          {
            key: 'areaSqm',
            label: '面积（㎡）',
            type: 'number' as const,
            props: { min: 0, precision: 3, class: 'w-full!' }
          },
          {
            key: 'lengthMm',
            label: '长度（mm）',
            type: 'number' as const,
            props: { min: 0, precision: 3, class: 'w-full!' }
          },
          {
            key: 'widthMm',
            label: '宽度（mm）',
            type: 'number' as const,
            props: { min: 0, precision: 3, class: 'w-full!' }
          },
          {
            key: 'thicknessMm',
            label: '厚度（mm）',
            type: 'number' as const,
            props: { min: 0, precision: 3, class: 'w-full!' }
          },
          ...(materialSerialEnabled.value
            ? [
                {
                  key: 'serialText',
                  label: '序列号清单',
                  span: 24,
                  type: 'textarea',
                  get props(): FormItem['props'] {
                    return { rows: 4, placeholder: '每行一个 SN；件数须等于入库数量' }
                  }
                }
              ]
            : [])
        ]
      : [
          ...(form.value.movementType === 'other_out' || form.value.movementType === 'transfer'
            ? [
                {
                  key: 'sourceProjectId',
                  label: '来源项目筛选',
                  type: 'select' as const,
                  options: [
                    { label: '公共库存', value: PUBLIC_SCOPE },
                    ...activeProjects.value.map((row) => ({
                      label: `${row.projectName} · ${row.projectCode}`,
                      value: row.id
                    }))
                  ],
                  props: {
                    clearable: true,
                    filterable: true,
                    placeholder: '全部项目与公共库存',
                    onChange: onSourceProjectChange
                  }
                },
                {
                  key: 'sourceConstructionNo',
                  label: '施工号筛选',
                  type: 'select' as const,
                  options: sourceSections.value.map((row) => ({
                    label: `${row.constructionNo} · ${row.sectionName}`,
                    value: row.constructionNo
                  })),
                  props: {
                    clearable: true,
                    filterable: true,
                    disabled:
                      !form.value.sourceProjectId || form.value.sourceProjectId === PUBLIC_SCOPE,
                    placeholder: '全部施工号',
                    onChange: resetSourceSelection
                  }
                }
              ]
            : []),
          {
            key: 'batchId',
            label: '来源批次',
            span: 24,
            type: 'dataSelect',
            get props(): FormItem['props'] {
              return {
                mode: 'table',
                multiple: false,
                showSelectedPanel: false,
                showPagination: true,
                modelValue: form.value.batchId || undefined,
                apiFn: batchApi,
                selectedData: selectedBatch.value ? [selectedBatch.value] : [],
                columns: batchColumns,
                disabled:
                  !selectedWarehouse.value ||
                  (form.value.movementType === 'sales_out' && !selectedShippingLine.value),
                title: '选择来源批次',
                subtitle: '只显示当前仓库有库存的批次；项目归属随批次带入',
                placeholder: '选择在库批次',
                searchPlaceholder: '输入批号或备注',
                labelKey: 'batchLabel',
                pageSize: 20,
                'onUpdate:selectedData': onBatchSelected,
                'onUpdate:modelValue': ($event: typeof form.value.batchId) => {
                  form.value.batchId = String($event || '') || null
                }
              }
            }
          },
          ...(selectedBatch.value?.material?.serialManagementEnabled || serials.value.length
            ? [
                {
                  key: 'serialIds',
                  label: '操作序列号',
                  type: 'select' as const,
                  span: 24,
                  options: serials.value
                    .filter(
                      (row) =>
                        !row.reservedWorkOrderId ||
                        row.reservedWorkOrderId === form.value.workOrderId
                    )
                    .map((row) => ({ label: row.serialNo, value: row.id })),
                  props: {
                    multiple: true,
                    filterable: true,
                    collapseTags: true,
                    collapseTagsTooltip: true
                  },
                  help: '逐件选择；被其他工单预留的 SN 不可使用。'
                }
              ]
            : []),
          ...(form.value.movementType === 'transfer'
            ? [
                {
                  key: 'targetWarehouseId',
                  label: '目标仓库',
                  help: '直接调拨的来源和目标须在同一仓库；跨仓库请使用分步调拨。',
                  type: 'input',
                  get props(): FormItem['props'] {
                    return {
                      modelValue: selectedWarehouse.value?.warehouseName || '',
                      placeholder: '先选择来源仓库',
                      disabled: true
                    }
                  }
                },
                {
                  key: 'targetOrganizationId',
                  label: '目标库存组织',
                  type: 'treeSelect' as const,
                  options: buildOrganizationSelectTree(
                    organizationTreeUtils.listToTree(
                      organizations.value.filter(
                        (row) => row.tenantId === selectedWarehouse.value?.tenantId
                      )
                    ),
                    availableOrganizations.value
                  ),
                  valueField: 'id',
                  labelField: 'name',
                  labelFn: (row: FormItemOption) => `${row.name ?? ''} · ${row.code ?? ''}`,
                  props: {
                    filterable: true,
                    checkStrictly: true,
                    renderAfterExpand: false,
                    disabled: !form.value.targetWarehouseId,
                    placeholder: '选择已启用库存的目标组织'
                  },
                  help: '同仓跨组织可直接调拨；组织变化会记录在库存流水。'
                },
                {
                  key: 'targetBinId',
                  label: '目标库位',
                  type: 'select' as const,
                  options: targetBins.value
                    .filter((row) => row.status === 'available')
                    .map((row) => ({ label: `${row.binCode} · ${row.binName}`, value: row.id })),
                  props: {
                    filterable: true,
                    clearable: true,
                    disabled: !targetWarehouse.value?.enableLocations,
                    placeholder: targetWarehouse.value?.enableLocations ? '选择库位' : '仓库直存'
                  }
                }
              ]
            : [])
        ]),
    {
      key: 'quantity',
      label: '业务数量',
      type: 'number',
      props: {
        min: 0.001,
        max:
          form.value.movementType === 'sales_out' && selectedShippingLine.value
            ? shippingRemaining.value
            : form.value.movementType === 'production_in' && selectedProductionOrder.value
              ? productionRemaining.value
              : undefined,
        precision: 3,
        disabled: Boolean(selectedPack.value),
        class: 'w-full!'
      },
      help:
        form.value.movementType === 'sales_out' && selectedShippingLine.value
          ? `该发货行尚需出库 ${shippingRemaining.value}`
          : form.value.movementType === 'production_in' && selectedProductionOrder.value
            ? `该工单已报工未入库 ${productionRemaining.value}`
            : undefined
    },
    {
      key: 'remark',
      label: '业务备注',
      type: 'input',
      span: 24,
      props: { type: 'textarea', rows: 2, maxlength: 500, showWordLimit: true }
    }
  ])
  const rules = computed(() => ({
    movementType: [{ required: true, message: '请选择业务类型', trigger: 'change' }],
    warehouseId: [{ required: true, message: '请选择仓库', trigger: 'change' }],
    materialId: isInbound.value
      ? [{ required: true, message: '请选择入库物料', trigger: 'change' }]
      : [],

    batchId: !isInbound.value
      ? [{ required: true, message: '请选择来源批次', trigger: 'change' }]
      : [],
    shippingNoticeId:
      form.value.movementType === 'sales_out'
        ? [{ required: true, message: '请选择发货通知单', trigger: 'change' }]
        : [],
    shippingLineId:
      form.value.movementType === 'sales_out'
        ? [{ required: true, message: '请选择发货物料行', trigger: 'change' }]
        : [],
    workOrderId:
      form.value.movementType === 'production_in'
        ? [{ required: true, message: '请选择 MES 工单', trigger: 'change' }]
        : [],
    binId:
      isInbound.value && selectedWarehouse.value?.enableLocations
        ? [{ required: true, message: '请选择库位', trigger: 'change' }]
        : [],
    constructionNo:
      isInbound.value && form.value.projectId
        ? [{ required: true, message: '请选择施工号', trigger: 'change' }]
        : [],
    targetWarehouseId:
      form.value.movementType === 'transfer'
        ? [{ required: true, message: '请选择目标仓库', trigger: 'change' }]
        : [],
    documentTypeId:
      form.value.movementType === 'transfer'
        ? [{ required: true, message: '请选择单据类型', trigger: 'change' }]
        : [],
    businessTypeId:
      form.value.movementType === 'transfer'
        ? [{ required: true, message: '请选择业务类型', trigger: 'change' }]
        : [],
    targetOrganizationId:
      form.value.movementType === 'transfer'
        ? [{ required: true, message: '请选择目标库存组织', trigger: 'change' }]
        : [],
    targetBinId:
      form.value.movementType === 'transfer' && targetWarehouse.value?.enableLocations
        ? [{ required: true, message: '请选择目标库位', trigger: 'change' }]
        : [],
    quantity: [
      {
        required: true,
        type: 'number' as const,
        min: 0.001,
        message: '请输入大于零的数量',
        trigger: 'change'
      }
    ]
  }))

  const materialApi = async ({ keyword, page, pageSize }: DataSelectFetchParams) => {
    const result = await fetchWmsMaterialOptions(
      selectedWarehouse.value?.tenantId || '',
      keyword,
      page,
      pageSize
    )
    return {
      data: result.data.map((row) => ({
        id: row.id,
        materialCode: row.materialCode,
        materialName: row.materialName,
        specificationModel: row.specificationModel,
        description: row.description
      })),
      total: result.total
    }
  }
  const scopedBatchQuery = computed<Partial<WmsStockQuery>>(() => ({
    warehouseId: form.value.warehouseId || undefined,
    materialId:
      form.value.movementType === 'sales_out' ? selectedShippingLine.value?.materialId : undefined,
    projectId:
      form.value.movementType === 'sales_out'
        ? selectedShippingNotice.value?.projectId || undefined
        : form.value.sourceProjectId && form.value.sourceProjectId !== PUBLIC_SCOPE
          ? form.value.sourceProjectId
          : undefined,
    publicOnly:
      form.value.movementType === 'sales_out'
        ? !selectedShippingNotice.value?.projectId
        : form.value.sourceProjectId === PUBLIC_SCOPE,
    constructionNo:
      form.value.movementType === 'sales_out'
        ? shippingConstructionNo.value || undefined
        : form.value.sourceConstructionNo || undefined,
    status: 'normal',
    positiveOnly: true
  }))
  const batchApi = async ({ keyword, page, pageSize }: DataSelectFetchParams) => {
    const result = await fetchWmsStockPage({
      ...scopedBatchQuery.value,
      keyword,
      current: page,
      size: pageSize
    })
    return {
      data: result.data.map((row) => ({
        ...row,
        batchLabel: `${row.material?.materialName || '物料'} · ${row.batchNo}`,
        binCode: row.bin?.binCode || '仓库直存'
      })),
      total: result.total
    }
  }
  let workOrderSearchRevision = 0
  async function searchWorkOrders(keyword: string): Promise<void> {
    const warehouseId = form.value.warehouseId
    if (!warehouseId) return
    const revision = ++workOrderSearchRevision
    try {
      const rows = await fetchWmsWorkOrderOptions(warehouseId, keyword)
      if (revision !== workOrderSearchRevision || warehouseId !== form.value.warehouseId) return
      const selected = workOrders.value.find((row) => row.id === form.value.workOrderId)
      workOrders.value =
        selected && !rows.some((row) => row.id === selected.id) ? [selected, ...rows] : rows
      loadError.value = false
    } catch {
      if (revision === workOrderSearchRevision) loadError.value = true
    }
  }
  async function onBatchSelected(rows: DataSelectRecord[]): Promise<void> {
    ++serialRequest
    serialLoading.value = false
    const row = rows[0]
    selectedBatch.value =
      row && typeof row.id === 'string' && typeof row.quantity === 'number'
        ? (row as WmsStockBatch & { batchLabel: string })
        : null
    form.value.serialIds = []
    serials.value = []
    serialLoadError.value = false
    if (!selectedBatch.value) return
    form.value.batchId = selectedBatch.value.id
    form.value.quantity = Math.min(1, selectedBatch.value.quantity)
    if (form.value.movementType === 'sales_out')
      form.value.quantity = Math.min(form.value.quantity, shippingRemaining.value)
    await loadSourceSerials()
  }
  async function loadSourceSerials(): Promise<void> {
    const batchId = selectedBatch.value?.id
    if (!batchId) return
    const request = ++serialRequest
    serialLoading.value = true
    serialLoadError.value = false
    try {
      const rows = await fetchWmsBatchSerials(batchId)
      if (request === serialRequest && selectedBatch.value?.id === batchId) serials.value = rows
    } catch {
      if (request === serialRequest && selectedBatch.value?.id === batchId)
        serialLoadError.value = true
    } finally {
      if (request === serialRequest) serialLoading.value = false
    }
  }
  async function applyScan(): Promise<void> {
    const code = scanText.value.trim()
    if (!code || !selectedWarehouse.value || scanning.value) return
    if (form.value.movementType === 'sales_out' && !selectedShippingLine.value)
      return void ElMessage.warning('请先选择发货通知单及物料行')
    if (isInbound.value) {
      if (materialSerialEnabled.value) {
        const existing = serialText.value.split(/[\s,，;；]+/).filter(Boolean)
        if (existing.includes(code)) return void ElMessage.warning('该序列号已录入')
        if (form.value.packId && existing.length + 1 > selectedPackPieces.value)
          return void ElMessage.warning('扫码 SN 数量不能超过确认垛包块数')
        serialText.value = [...existing, code].join('\n')
        if (!form.value.packId) form.value.quantity = existing.length + 1
        ElMessage.success(`已录入 SN：${code}`)
      } else if (materialBatchEnabled.value) {
        ElMessage.info('该物料的批号将在入库时自动生成')
      } else {
        form.value.batchNo = code
        ElMessage.success(`已带入批号：${code}`)
      }
      scanText.value = ''
      return
    }
    if (selectedBatch.value) {
      const serial = serials.value.find((row) => row.serialNo === code)
      if (serial) {
        if (serial.reservedWorkOrderId && serial.reservedWorkOrderId !== form.value.workOrderId)
          return void ElMessage.warning('该 SN 已被其他工单预留')
        if (form.value.serialIds?.includes(serial.id)) return void ElMessage.warning('该 SN 已选择')
        form.value.serialIds = [...(form.value.serialIds || []), serial.id]
        form.value.quantity = form.value.serialIds.length
        scanText.value = ''
        ElMessage.success(`已选择 SN：${code}`)
        return
      }
    }
    scanning.value = true
    try {
      const result = await fetchWmsStockPage({
        ...scopedBatchQuery.value,
        batchNo: code,
        current: 1,
        size: 2
      })
      const matches = result.data.map((row) => ({
        ...row,
        batchLabel: `${row.material?.materialName || '物料'} · ${row.batchNo}`,
        binCode: row.bin?.binCode || '仓库直存'
      }))
      if (matches.length !== 1) {
        ElMessage.warning(
          matches.length
            ? '该批号对应多个库存行，请在来源批次选择库位'
            : '当前仓库与项目施工号范围内未找到该批号'
        )
        return
      }
      await onBatchSelected(matches)
      scanText.value = ''
      ElMessage.success(`已选择批次：${code}`)
    } catch {
      ElMessage.warning('批号查询失败，请检查网络后重试')
    } finally {
      scanning.value = false
    }
  }
  function resetSourceSelection(): void {
    ++serialRequest
    serialLoading.value = false
    form.value.batchId = null
    form.value.serialIds = []
    selectedBatch.value = null
    serials.value = []
    serialLoadError.value = false
  }
  function onSourceProjectChange(): void {
    form.value.sourceConstructionNo = null
    resetSourceSelection()
  }
  function onIssueWorkOrderChange(): void {
    const order = workOrders.value.find((row) => row.id === form.value.workOrderId)
    form.value.sourceProjectId = order ? order.projectId || PUBLIC_SCOPE : null
    form.value.sourceConstructionNo = order?.constructionNo || null
    resetSourceSelection()
  }
  let productionPackRevision = 0
  function resetDependent(): void {
    productionPackRevision++
    productionPackLoading.value = false
    resetSourceSelection()
    form.value.materialId = null
    form.value.workOrderId = null
    form.value.packId = null
    selectedMaterial.value = []
    packs.value = []
  }
  async function onMovementTypeChange(): Promise<void> {
    resetDependent()
    form.value.shippingNoticeId = null
    form.value.shippingLineId = null
    form.value.referenceNo = null
    shippingNotices.value = []
    await onWarehouseChange()
  }
  async function onProductionOrderChange(): Promise<void> {
    const order = selectedProductionOrder.value
    form.value.packId = null
    form.value.binId = null
    packs.value = []
    form.value.materialId = order?.materialId || null
    form.value.projectId = order?.projectId || null
    form.value.constructionNo = order?.constructionNo || null
    form.value.referenceNo = order?.workOrderNo || null
    form.value.quantity = Math.min(1, productionRemaining.value)
    requestedWorkOrderId.value = ''
    await loadProductionPacks()
  }
  async function loadProductionPacks(): Promise<void> {
    const revision = ++productionPackRevision
    const order = selectedProductionOrder.value
    const warehouseId = form.value.warehouseId
    const stillCurrent = () =>
      revision === productionPackRevision &&
      form.value.movementType === 'production_in' &&
      form.value.warehouseId === warehouseId &&
      form.value.workOrderId === order?.id
    productionPackLoading.value = Boolean(order)
    if (!order) return
    try {
      const rows = await fetchWmsPackOptions(order.id)
      if (!stillCurrent()) return
      packs.value = rows
      loadError.value = false
    } catch {
      if (stillCurrent()) loadError.value = true
    } finally {
      if (revision === productionPackRevision) productionPackLoading.value = false
    }
  }
  function onPackChange(): void {
    if (!selectedPack.value) {
      form.value.quantity = Math.min(1, productionRemaining.value)
      return
    }
    form.value.quantity = selectedPack.value.stockQuantity
    if (!materialBatchEnabled.value && !form.value.batchNo)
      form.value.batchNo = selectedPack.value.packNo
  }
  function onShippingNoticeChange(): void {
    resetDependent()
    form.value.shippingLineId = null
    form.value.referenceNo = selectedShippingNotice.value?.documentNo || null
    requestedShippingNoticeId.value = ''
    requestedShippingNoticeUnavailable.value = false
  }
  function onShippingLineChange(): void {
    resetDependent()
    form.value.quantity = Math.min(1, shippingRemaining.value)
  }
  let warehouseOptionsRevision = 0
  async function onWarehouseChange(): Promise<void> {
    requestedShippingNoticeUnavailable.value = false
    workOrderSearchRevision++
    resetDependent()
    form.value.binId = null
    form.value.targetWarehouseId = null
    form.value.targetOrganizationId = null
    form.value.documentTypeId = null
    form.value.businessTypeId = null
    form.value.targetBinId = null
    targetBins.value = []
    form.value.projectId = null
    form.value.constructionNo = null
    form.value.sourceProjectId = null
    form.value.sourceConstructionNo = null
    form.value.shippingNoticeId = null
    form.value.shippingLineId = null
    form.value.referenceNo = null
    shippingNotices.value = []
    const id = form.value.warehouseId
    if (form.value.movementType === 'transfer') {
      form.value.targetWarehouseId = id || null
      form.value.targetOrganizationId = null
    }
    await loadWarehouseOptions()
  }
  async function loadWarehouseOptions(): Promise<void> {
    const revision = ++warehouseOptionsRevision
    const id = form.value.warehouseId
    try {
      const [
        binRows,
        orderRows,
        noticeRows,
        organizationResult,
        documentRows,
        businessRows,
        menuId
      ] = id
        ? await Promise.all([
            form.value.movementType === 'sales_out' ? [] : fetchWmsBins(id),
            form.value.movementType === 'production_in' || form.value.movementType === 'other_out'
              ? fetchWmsWorkOrderOptions(id)
              : [],
            form.value.movementType === 'sales_out'
              ? fetchWmsShippingNotices(selectedWarehouse.value?.tenantId || '')
              : [],
            form.value.movementType === 'transfer'
              ? fetchWmsInventoryOrganizations({
                  tenantId: selectedWarehouse.value?.tenantId,
                  enabled: 'enabled',
                  current: 1,
                  size: 2000
                })
              : { data: [] as WmsInventoryOrganization[] },
            form.value.movementType === 'transfer'
              ? fetchWmsInitialDocumentTypes(
                  selectedWarehouse.value?.tenantId || '',
                  'WmsDirectTransfer'
                )
              : [],
            form.value.movementType === 'transfer'
              ? fetchWmsInitialOptions('mdm_business_type', selectedWarehouse.value?.tenantId || '')
              : [],
            form.value.movementType === 'transfer' ? fetchWmsInitialMenuId('WmsDirectTransfer') : ''
          ])
        : [[], [], [], { data: [] as WmsInventoryOrganization[] }, [], [], '']
      if (revision !== warehouseOptionsRevision || form.value.warehouseId !== id) return
      sourceBins.value = binRows
      targetBins.value = form.value.movementType === 'transfer' ? binRows : []
      workOrders.value = orderRows
      shippingNotices.value = noticeRows
      organizations.value = organizationResult.data
      documentTypes.value = documentRows
      businessTypes.value = businessRows
      directTransferMenuId.value = menuId
      if (form.value.movementType === 'transfer') {
        if (!availableOrganizations.value.some((row) => row.id === form.value.targetOrganizationId))
          form.value.targetOrganizationId =
            availableOrganizations.value.find((row) => row.isDefault)?.id ||
            availableOrganizations.value.find(
              (row) => row.id === selectedWarehouse.value?.organizationId
            )?.id ||
            null
        if (!documentRows.some((row) => row.id === form.value.documentTypeId))
          form.value.documentTypeId = documentRows.find((row) => row.isDefault)?.id || null
        onDocumentTypeChange()
      }
      loadError.value = false
      if (id && form.value.movementType === 'sales_out' && requestedShippingNoticeId.value) {
        const requestedNotice =
          noticeRows.find((row) => row.id === requestedShippingNoticeId.value) ||
          (
            await fetchWmsShippingNotices(
              selectedWarehouse.value?.tenantId || '',
              requestedShippingNoticeId.value
            )
          )[0]
        if (requestedNotice) {
          if (!noticeRows.some((row) => row.id === requestedNotice.id))
            shippingNotices.value = [requestedNotice, ...noticeRows]
          form.value.shippingNoticeId = requestedNotice.id
          onShippingNoticeChange()
        } else {
          requestedShippingNoticeUnavailable.value = true
        }
      }
      if (
        id &&
        form.value.movementType === 'production_in' &&
        requestedWorkOrderId.value &&
        !orderRows.some((row) => row.id === requestedWorkOrderId.value)
      ) {
        workOrders.value = [
          ...(await fetchWmsWorkOrderOptions(id, requestedWorkOrderId.value)),
          ...orderRows
        ]
      }
      if (
        form.value.movementType === 'production_in' &&
        requestedWorkOrderId.value &&
        workOrders.value.some((row) => row.id === requestedWorkOrderId.value)
      ) {
        form.value.workOrderId = requestedWorkOrderId.value
        await onProductionOrderChange()
      }
    } catch {
      if (revision !== warehouseOptionsRevision) return
      sourceBins.value = []
      targetBins.value = []
      workOrders.value = []
      shippingNotices.value = []
      organizations.value = []
      documentTypes.value = []
      businessTypes.value = []
      directTransferMenuId.value = ''
      loadError.value = true
    }
  }
  function resetForm(): void {
    productionPackRevision++
    productionPackLoading.value = false
    warehouseOptionsRevision++
    Object.assign(form.value, {
      movementType: 'purchase_in',
      quantity: 1,
      materialId: null,
      warehouseId: null,
      binId: null,
      batchNo: null,
      batchId: null,
      targetWarehouseId: null,
      targetOrganizationId: null,
      documentTypeId: null,
      businessTypeId: null,
      targetBinId: null,
      workOrderId: null,
      packId: null,
      projectId: null,
      constructionNo: null,
      sourceProjectId: null,
      sourceConstructionNo: null,
      referenceNo: null,
      remark: null,
      areaSqm: null,
      lengthMm: null,
      widthMm: null,
      thicknessMm: null,
      unitCost: null,
      serialIds: [],
      serialNos: [],
      shippingNoticeId: null,
      shippingLineId: null
    })
    serialText.value = ''
    scanText.value = ''
    resetSourceSelection()
    selectedMaterial.value = []
    shippingNotices.value = []
    formRef.value?.clearValidate()
  }
  const serialText = ref('')
  let materialControlRevision = 0
  async function loadMaterialControl(): Promise<void> {
    const id = form.value.materialId
    const revision = ++materialControlRevision
    materialControlLoading.value = Boolean(id)
    materialControlError.value = false
    materialSerialEnabled.value = false
    materialBatchEnabled.value = false
    try {
      const control = id ? await fetchWmsMaterialControl(id) : null
      if (revision !== materialControlRevision || form.value.materialId !== id) return
      if (id && !control) throw new Error('当前物料库存规则不可用')
      materialSerialEnabled.value = Boolean(control?.serialManagementEnabled)
      materialBatchEnabled.value = Boolean(control?.batchManagementEnabled)
      if (materialBatchEnabled.value) form.value.batchNo = null
    } catch {
      if (revision !== materialControlRevision || form.value.materialId !== id) return
      materialControlError.value = true
      await nextTick()
      if (revision === materialControlRevision && form.value.materialId === id) {
        materialControlFeedbackRef.value?.scrollIntoView({ block: 'nearest', behavior: 'auto' })
      }
    } finally {
      if (revision === materialControlRevision) materialControlLoading.value = false
    }
  }
  watch(
    () => form.value.materialId,
    () => {
      form.value.binId = null
      serialText.value = ''
      void loadMaterialControl()
    }
  )
  watch(effectiveTenantId, () => {
    resetForm()
    void loadOptions()
  })
  async function loadOptions(): Promise<void> {
    loadError.value = false
    try {
      const [warehouseRows, projectRows, sectionRows] = await Promise.all([
        fetchWmsWarehouses(),
        fetchWmsProjects(),
        fetchWmsProjectSections()
      ])
      warehouses.value = warehouseRows
      projects.value = projectRows
      sections.value = sectionRows
    } catch {
      loadError.value = true
    }
  }
  async function retryOptions(): Promise<void> {
    await loadOptions()
    if (!loadError.value && selectedWarehouse.value) await loadWarehouseOptions()
    if (!loadError.value && form.value.movementType === 'production_in') await loadProductionPacks()
  }
  async function submit(): Promise<void> {
    if (
      submitting.value ||
      loadError.value ||
      materialControlLoading.value ||
      productionPackLoading.value ||
      materialControlError.value
    )
      return
    submitting.value = true
    try {
      if (!(await validateArtFormForSubmit(formRef.value))) return
      if (!selectedWarehouse.value) return
      if (isInbound.value && form.value.projectId && !form.value.constructionNo)
        return void ElMessage.warning('请选择项目施工号')
      if (form.value.movementType === 'production_in') {
        if (!selectedProductionOrder.value)
          return void ElMessage.warning('请选择已报工且待入库的 MES 工单')
        if (
          form.value.materialId !== selectedProductionOrder.value.materialId ||
          (form.value.projectId || null) !== (selectedProductionOrder.value.projectId || null) ||
          (form.value.constructionNo || null) !==
            (selectedProductionOrder.value.constructionNo || null)
        )
          return void ElMessage.warning('入库物料和项目施工号须与 MES 工单一致')
        if (
          (selectedPack.value?.productionQuantity ?? form.value.quantity) >
          productionRemaining.value
        )
          return void ElMessage.warning('入库数量超过工单已报工未入库数量')
        if (
          form.value.packId &&
          (!selectedPack.value || form.value.quantity !== selectedPack.value.stockQuantity)
        )
          return void ElMessage.warning('排包须按整包面积换算数量入库')
      }
      if (
        !isInbound.value &&
        (!selectedBatch.value || serialLoadError.value || serialLoading.value)
      )
        return void ElMessage.warning('请先选择可用来源批次')
      if (!isInbound.value && form.value.quantity > (selectedBatch.value?.quantity || 0))
        return void ElMessage.warning('业务数量超过来源批次在库数量')
      if (form.value.movementType === 'sales_out') {
        if (!selectedShippingNotice.value || !selectedShippingLine.value || !selectedBatch.value)
          return void ElMessage.warning('请选择已提交的发货通知单、物料行和来源批次')
        if (selectedShippingNotice.value.projectId && !shippingConstructionNo.value)
          return void ElMessage.warning('项目发货通知单缺少施工号，请先在 SCM 补齐')
        if (
          selectedShippingLine.value.materialId !== selectedBatch.value.materialId ||
          selectedShippingNotice.value.projectId !== selectedBatch.value.projectId ||
          shippingConstructionNo.value !== selectedBatch.value.constructionNo
        )
          return void ElMessage.warning('来源批次的物料或项目施工号与发货明细不一致')
        if (form.value.quantity > shippingRemaining.value)
          return void ElMessage.warning('出库数量超过发货明细待出数量')
      }
      if (
        form.value.movementType === 'transfer' &&
        form.value.warehouseId !== form.value.targetWarehouseId
      )
        return void ElMessage.warning('直接调拨仅适用于同一仓库，跨仓库请办理分步调拨')
      if (
        form.value.movementType === 'transfer' &&
        form.value.warehouseId === form.value.targetWarehouseId &&
        (selectedBatch.value?.binId || null) === (form.value.targetBinId || null) &&
        selectedBatch.value?.organizationId === form.value.targetOrganizationId
      )
        return void ElMessage.warning('目标仓位与库存组织均未变化')
      const serialNos = serialText.value
        .split(/[\s,，;；]+/)
        .map((value) => value.trim())
        .filter(Boolean)
      if (
        isInbound.value &&
        materialSerialEnabled.value &&
        (form.value.quantity % 1 !== 0 ||
          serialNos.length !== form.value.quantity ||
          new Set(serialNos).size !== serialNos.length)
      )
        return void ElMessage.warning('序列号物料须逐件填写唯一 SN，件数与入库数量一致')
      if (
        !isInbound.value &&
        (selectedBatch.value?.material?.serialManagementEnabled || serials.value.length) &&
        (form.value.quantity % 1 !== 0 || form.value.serialIds?.length !== form.value.quantity)
      )
        return void ElMessage.warning('请选择与业务数量相同的 SN')
      await postWmsInventoryMovement({
        ...omit(form.value, ['sourceProjectId', 'sourceConstructionNo']),
        materialId: isInbound.value ? form.value.materialId : undefined,
        projectId: isInbound.value
          ? form.value.projectId || null
          : selectedBatch.value?.projectId || null,
        constructionNo: isInbound.value
          ? form.value.constructionNo || null
          : selectedBatch.value?.constructionNo || null,
        serialNos: isInbound.value ? serialNos : [],
        serialIds: isInbound.value ? [] : form.value.serialIds || []
      })
      resetForm()
    } catch {
      // ArtForm 和 API provider 已展示字段或业务错误。
    } finally {
      submitting.value = false
    }
  }
  onMounted(async () => {
    await loadOptions()
    const requestedType = route.query.movementType
    if (
      requestedType !== 'sales_out' &&
      requestedType !== 'production_in' &&
      requestedType !== 'other_out' &&
      requestedType !== 'transfer'
    )
      return
    form.value.movementType = requestedType
    const warehouseId = route.query.warehouseId
    if (typeof warehouseId !== 'string' || !warehouses.value.some((row) => row.id === warehouseId))
      return
    form.value.warehouseId = warehouseId
    await onWarehouseChange()
  })
</script>

<style scoped lang="scss">
  @media (width <= 767px) {
    :deep(.wms-stock-operation-form .el-col) {
      flex: 0 0 100%;
      max-width: 100%;
    }
  }
</style>
