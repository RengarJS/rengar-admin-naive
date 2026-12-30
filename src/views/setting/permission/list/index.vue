<template>
  <NCard>
    <NForm inline label-placement="left" size="small" class="flex flex-wrap gap-y-2">
      <NFormItem label="模块分组">
        <NInput v-model:value="searchForm.group" placeholder="请输入分组" clearable @keyup.enter="handleSearch" />
      </NFormItem>
      <NFormItem label="权限名">
        <NInput v-model:value="searchForm.name" placeholder="请输入权限名" clearable @keyup.enter="handleSearch" />
      </NFormItem>
      <NFormItem label="请求方法">
        <NSelect
          v-model:value="searchForm.method"
          :options="methodOptions"
          placeholder="全部"
          clearable
          class="w-[120px]"
        />
      </NFormItem>
      <NFormItem label="路由">
        <NInput v-model:value="searchForm.path" placeholder="请输入路由" clearable @keyup.enter="handleSearch" />
      </NFormItem>
      <NFormItem label="状态">
        <NSelect
          v-model:value="searchForm.status"
          :options="statusOptions"
          placeholder="全部"
          clearable
          class="w-[110px]"
        />
      </NFormItem>
      <NFormItem>
        <NSpace>
          <NButton type="primary" @click="handleSearch">查询</NButton>
          <NButton @click="handleReset">重置</NButton>
        </NSpace>
      </NFormItem>
    </NForm>

    <NDataTable class="mt-4" :columns :data="tableData" :loading remote :pagination :scroll-x="760"></NDataTable>
  </NCard>
</template>

<script setup lang="tsx">
import { NTag, type DataTableColumns } from 'naive-ui'
import { permissionPageListApi } from '@/api/setting/permission'
import { to } from 'await-to-js'

definePage({
  meta: {
    title: '权限列表',
    hideInMenu: true,
    activeMenu: '/setting/permission',
  },
})

const METHOD_TAG_TYPE: Record<string, 'success' | 'info' | 'warning' | 'error' | 'default'> = {
  GET: 'info',
  POST: 'success',
  PUT: 'warning',
  PATCH: 'warning',
  DELETE: 'error',
}

const methodOptions = [
  { label: 'GET', value: 'GET' },
  { label: 'POST', value: 'POST' },
  { label: 'PUT', value: 'PUT' },
  { label: 'PATCH', value: 'PATCH' },
  { label: 'DELETE', value: 'DELETE' },
]

const statusOptions = [
  { label: '启用', value: 1 },
  { label: '禁用', value: 0 },
]

const searchForm = reactive<{
  group: string
  name: string
  method: string | null
  path: string
  status: Api.Common.EnableStatus | null
}>({
  group: '',
  name: '',
  method: null,
  path: '',
  status: null,
})

const loading = ref(false)
const tableData = ref<Api.Setting.Permission[]>([])
const columns: DataTableColumns<Api.Setting.Permission> = [
  {
    title: 'id',
    key: 'id',
    width: 80,
  },
  {
    title: '模块分组',
    key: 'group',
    width: 120,
    render(row) {
      return <NTag bordered={false}>{row.group}</NTag>
    },
  },
  {
    title: '权限名',
    key: 'name',
  },
  {
    title: '请求方法',
    key: 'method',
    width: 110,
    render(row) {
      const method = (row.method || 'POST').toUpperCase()
      return (
        <NTag size="small" bordered={false} type={METHOD_TAG_TYPE[method] ?? 'default'}>
          {method}
        </NTag>
      )
    },
  },
  {
    title: '路由',
    key: 'path',
  },
  {
    title: '状态',
    key: 'status',
    width: 100,
    render(row) {
      return <NTag type={row.status === 1 ? 'success' : 'error'}>{row.status === 1 ? '启用' : '禁用'}</NTag>
    },
  },
]

const pagination = reactive({
  page: 1,
  pageSize: 10,
  itemCount: 0,
  onChange: (page: number) => {
    pagination.page = page
    getPageList()
  },
})

async function getPageList() {
  loading.value = true
  const params: Api.Common.PageDTO = {
    current: pagination.page,
    size: pagination.pageSize,
  }
  if (searchForm.group.trim()) params.group = searchForm.group.trim()
  if (searchForm.name.trim()) params.name = searchForm.name.trim()
  if (searchForm.method) params.method = searchForm.method
  if (searchForm.path.trim()) params.path = searchForm.path.trim()
  if (searchForm.status !== null) params.status = searchForm.status

  const [err, data] = await to(permissionPageListApi(params))
  loading.value = false
  if (err) {
    tableData.value = []
    return
  }
  tableData.value = data.records
  pagination.itemCount = data.total
}

function handleSearch() {
  pagination.page = 1
  getPageList()
}

function handleReset() {
  searchForm.group = ''
  searchForm.name = ''
  searchForm.method = null
  searchForm.path = ''
  searchForm.status = null
  pagination.page = 1
  getPageList()
}

getPageList()
</script>

<style scoped></style>
