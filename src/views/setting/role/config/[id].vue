<template>
  <div class="max-w-[900px]">
    <NCard title="角色权限配置" size="small">
      <NTabs v-model:value="activeTab" type="line" animated>
        <NTabPane name="menu" tab="菜单权限">
          <NSpin :show="menuLoading">
            <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
              <NInput v-model:value="menuPattern" placeholder="搜索菜单或按钮" clearable class="max-w-[320px]" />
              <NButton v-role="'btn0014'" type="primary" :loading="saveMenuLoading" @click="handleSaveMenu">
                保存菜单权限
              </NButton>
            </div>

            <NTree
              ref="menuTreeRef"
              v-model:checked-keys="checkedMenuKeys"
              :data="menuTree"
              :pattern="menuPattern"
              label-field="name"
              key-field="id"
              checkable
              cascade
              block-line
              :show-irrelevant-nodes="true"
            />
          </NSpin>
        </NTabPane>

        <NTabPane name="api" tab="接口权限">
          <NSpin :show="apiLoading">
            <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
              <NInput
                v-model:value="apiPattern"
                placeholder="搜索分组、接口名称、路径或方法"
                clearable
                class="max-w-[320px]"
              />
              <NSpace>
                <NButton size="small" @click="handleSelectAllApis">全选</NButton>
                <NButton size="small" @click="handleClearAllApis">清空</NButton>
                <NButton v-role="'btn0014'" type="primary" :loading="saveApiLoading" @click="handleSaveApi">
                  保存接口权限
                </NButton>
              </NSpace>
            </div>

            <NTree
              v-model:checked-keys="checkedApiKeys"
              :data="apiTree"
              :pattern="apiPattern"
              :filter="filterApiNode"
              :render-label="renderApiLabel"
              key-field="key"
              label-field="label"
              default-expand-all
              checkable
              cascade
              block-line
              :show-irrelevant-nodes="false"
            />
          </NSpin>
        </NTabPane>
      </NTabs>
    </NCard>
  </div>
</template>

<script setup lang="tsx">
import { menuButtonEnabledTreeApi } from '@/api/setting/menu'
import { permissionEnabledListApi } from '@/api/setting/permission'
import { roleApiConfigApi, roleApiConfigDetailApi, roleConfigApi, roleConfigDetailApi } from '@/api/setting/role'
import { to } from 'await-to-js'
import { NTag, NText, type TreeInst, type TreeOption } from 'naive-ui'

definePage({
  meta: {
    title: '角色配置',
    hideInMenu: true,
    activeMenu: '/setting/role',
    roles: 'menu0007',
  },
})

interface ApiTreeNode extends TreeOption {
  key: string
  label: string
  isGroup: boolean
  groupName?: string
  method?: string
  path?: string
  name?: string
  children?: ApiTreeNode[]
}

const METHOD_TAG_TYPE: Record<string, 'success' | 'info' | 'warning' | 'error' | 'default'> = {
  GET: 'info',
  POST: 'success',
  PUT: 'warning',
  PATCH: 'warning',
  DELETE: 'error',
}

const GROUP_KEY_PREFIX = 'group:'

function buildPermissionKey(method: string, path: string): string {
  return `${method.toUpperCase()}:${path}`
}

function parsePermissionKey(key: string): Api.Setting.RolePermissionItem | null {
  if (key.startsWith(GROUP_KEY_PREFIX)) return null
  const sepIndex = key.indexOf(':')
  if (sepIndex <= 0) return null
  return {
    method: key.slice(0, sepIndex),
    path: key.slice(sepIndex + 1),
  }
}

const route = useRoute<'/setting/role/config/[id]'>()
const id = Number(route.params.id)
const activeTab = ref<'menu' | 'api'>('menu')

// ====== 菜单权限（仅控制前端菜单与按钮显隐）======
const checkedMenuKeys = ref<number[]>([])
const menuTree = ref<Api.Setting.MenuTree[]>([])
const menuLoading = ref(false)
const saveMenuLoading = ref(false)
const menuPattern = ref('')
const menuTreeRef = ref<TreeInst | null>(null)

function extractLeafIds(nodes: Api.Setting.MenuTree[], rawIdSet: Set<number>): number[] {
  const leafIds: number[] = []

  function traverse(node: Api.Setting.MenuTree) {
    const isLeaf = !node.children || node.children.length === 0
    if (isLeaf) {
      if (rawIdSet.has(node.id)) {
        leafIds.push(node.id)
      }
    } else {
      node.children!.forEach(traverse)
    }
  }

  nodes.forEach(traverse)
  return leafIds
}

async function getMenuTree() {
  menuLoading.value = true
  const [err, tree] = await to(menuButtonEnabledTreeApi())
  const [detailErr, menuIds] = await to(roleConfigDetailApi(id))
  menuLoading.value = false

  if (err || detailErr) return

  menuTree.value = tree
  checkedMenuKeys.value = extractLeafIds(tree, new Set(menuIds))
}

async function handleSaveMenu() {
  saveMenuLoading.value = true
  const halfIds = (menuTreeRef.value?.getIndeterminateData().keys as number[]) ?? []
  const [err] = await to(
    roleConfigApi({
      id,
      menuIds: [...new Set([...unref(checkedMenuKeys), ...halfIds])],
    }),
  )

  saveMenuLoading.value = false
  if (err) return
  window.$message.success('菜单权限保存成功')
}

// ====== 接口权限（按 method + path 绑定后端接口）======
const apiLoading = ref(false)
const saveApiLoading = ref(false)
const apiPattern = ref('')
const apiTree = ref<ApiTreeNode[]>([])
const allApiLeafKeys = ref<string[]>([])
const checkedApiKeys = ref<string[]>([])

function buildApiTree(permissions: Api.Setting.Permission[]): ApiTreeNode[] {
  const groupMap = new Map<string, Api.Setting.Permission[]>()
  for (const item of permissions) {
    const groupName = item.group || '默认分组'
    const list = groupMap.get(groupName) ?? []
    list.push(item)
    groupMap.set(groupName, list)
  }

  const nodes: ApiTreeNode[] = []
  for (const [groupName, items] of groupMap.entries()) {
    const children: ApiTreeNode[] = items.map((item) => {
      const method = (item.method || 'POST').toUpperCase()
      return {
        key: buildPermissionKey(method, item.path),
        label: `${item.name} ${method} ${item.path}`,
        isGroup: false,
        groupName,
        method,
        path: item.path,
        name: item.name,
      }
    })

    nodes.push({
      key: `${GROUP_KEY_PREFIX}${groupName}`,
      label: `${groupName}（${children.length}）`,
      isGroup: true,
      groupName,
      children,
    })
  }
  return nodes
}

function filterApiNode(pattern: string, option: TreeOption): boolean {
  const keyword = pattern.trim().toLowerCase()
  if (!keyword) return true
  const node = option as ApiTreeNode
  if (node.isGroup) {
    return (node.groupName ?? '').toLowerCase().includes(keyword)
  }
  return (
    (node.name ?? '').toLowerCase().includes(keyword) ||
    (node.path ?? '').toLowerCase().includes(keyword) ||
    (node.method ?? '').toLowerCase().includes(keyword) ||
    (node.groupName ?? '').toLowerCase().includes(keyword)
  )
}

function renderApiLabel({ option }: { option: TreeOption }) {
  const node = option as ApiTreeNode
  if (node.isGroup) {
    return <span class="font-medium">{node.label}</span>
  }
  const method = node.method ?? 'POST'
  return (
    <div class="flex flex-wrap items-center gap-2 py-0.5">
      <NTag size="small" bordered={false} type={METHOD_TAG_TYPE[method] ?? 'default'}>
        {method}
      </NTag>
      <span>{node.name}</span>
      <NText depth={3} class="text-xs font-mono">
        {node.path}
      </NText>
    </div>
  )
}

async function getApiPermissions() {
  apiLoading.value = true
  const [permErr, permissions] = await to(permissionEnabledListApi())
  const [detailErr, assigned] = await to(roleApiConfigDetailApi(id))
  apiLoading.value = false

  if (permErr || detailErr) return

  const enabledList = permissions ?? []
  apiTree.value = buildApiTree(enabledList)

  const validKeySet = new Set(enabledList.map((item) => buildPermissionKey(item.method || 'POST', item.path)))
  allApiLeafKeys.value = Array.from(validKeySet)

  // 只勾选仍存在于启用列表里的叶子节点，让 NTree 自动计算分组的半选/全选态
  checkedApiKeys.value = (assigned ?? [])
    .map((item) => buildPermissionKey(item.method, item.path))
    .filter((key) => validKeySet.has(key))
}

function handleSelectAllApis() {
  checkedApiKeys.value = [...allApiLeafKeys.value]
}

function handleClearAllApis() {
  checkedApiKeys.value = []
}

async function handleSaveApi() {
  saveApiLoading.value = true
  const permissions: Api.Setting.RolePermissionItem[] = []
  for (const key of checkedApiKeys.value) {
    const parsed = parsePermissionKey(key)
    if (parsed) {
      permissions.push(parsed)
    }
  }

  const [err] = await to(
    roleApiConfigApi({
      id,
      permissions,
    }),
  )

  saveApiLoading.value = false
  if (err) return
  window.$message.success('接口权限保存成功')
}

getMenuTree()
getApiPermissions()
</script>

<style scoped></style>
