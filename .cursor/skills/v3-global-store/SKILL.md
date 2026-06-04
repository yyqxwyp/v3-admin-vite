---
name: v3-global-store
description: >-
  在 v3-admin-vite 中创建或更新 Pinia 全局状态（state/getters/actions），保证类型明确、更新可追踪、逻辑可复用。
  当用户提到"加全局状态/新增 Pinia 仓库/store/跨页面共享数据/全局共享状态/全局缓存"等需求时使用。
  Use when user asks to create/modify global state, Pinia store, shared app-level data, or cross-page state sync.
---

## 指令

1. **先确认归属**：判断状态是"全局共享"还是"页面私有"。仅当多个页面或布局层共享时放入 `src/pinia/stores`；页面私有状态放入对应页面的 `composables/` 下（参考 `src/pages/login/composables`）。
2. **先定义类型**：为 state 建立明确 TypeScript 类型（接口或类型别名），与 store 写在同一文件并 `export`，禁用 `any` 与隐式结构（参考 `tags-view.ts` 的 `TagView`）。
3. **最小 state**：state 只存源数据，派生值用 `computed` 暴露，不要把可计算字段冗余进 state。
4. **state 拆分粒度**：优先把字段拆成多个独立 `ref`（如 `user.ts` 的 `token` / `roles` / `username`），不要把所有字段塞进单个 `ref<XxxState>` 对象，避免外部访问变成 `store.state.foo`。
5. **动作命名遵循仓库约定**：
   - 整体覆盖：`setXxx`
   - 合并更新（有则更新，无则新增）：`upsertXxx`
   - 重置：`resetXxxState` / `resetToken`
   - 集合增删：`addXxx` / `delXxx` / `delAllXxx` / `delOthersXxx`（参考 `tags-view.ts`）
   - 切换布尔/枚举：`toggleXxx`（参考 `app.ts`）
6. **更新可追踪**：修改 state 保持单一入口（统一 action）；任何接受外部对象的 setter / upsert，赋值前必须做浅拷贝 `{ ...value }`，避免外部引用污染仓库（参考 `tags-view.ts` 的 `addVisitedView` 对 `view` 做 `{ ...view }`）。
7. **跨 store 调用必须在 setup 函数体内**：在 `defineStore` 的 setup 函数内 `useXxxStore()`，禁止在模块顶层调用（参考 `user.ts` 第 16-18 行、`tags-view.ts` 第 9 行）。
8. **必须额外导出 `useXxxStoreOutside`**：用于路由守卫、http 拦截器、其他工具函数等 setup 外场景；仓库内所有 store 都遵循此约定。
9. **store ID 与文件名一致（kebab-case）**：`tags-view.ts → "tags-view"`、`user.ts → "user"`。
10. **依赖 auto-imports，禁止显式 import**：`defineStore` / `ref` / `computed` / `reactive` / `watch` / `watchEffect` / `storeToRefs` 等都由 `unplugin-auto-import` 自动注入，不要写 `import { defineStore } from "pinia"` 之类的语句。
11. **持久化**：本地存储工具统一从 `@@/utils/local-storage` 导入；需要刷新后保留时，在 store 内用 `watch` / `watchEffect` 自动同步（参考 `settings.ts` 第 25-29 行、`tags-view.ts` 第 16-19 行）。不使用 pinia 持久化插件，未启用持久化时不要默认写入本地存储。
12. **使用方解构需 `storeToRefs`**：组件内解构响应式字段时使用 `storeToRefs(store)`，否则会丢失响应式。

## 推荐骨架（基础版）

```ts
import { pinia } from "@/pinia"

export interface TenantInfo {
  id?: string | number
  name?: string
  [key: string]: unknown
}

const getDefaultTenantInfo = (): TenantInfo => ({})

export const useTenantStore = defineStore("tenant", () => {
  const tenantId = ref<string>("")
  const tenantInfo = ref<TenantInfo>(getDefaultTenantInfo())

  // 派生数据用 computed
  const isReady = computed(() => Boolean(tenantId.value))

  // 设置租户 ID
  const setTenantId = (value: string) => {
    tenantId.value = value
  }

  // 整体覆盖租户信息（浅拷贝避免外部引用污染）
  const setTenantInfo = (value: TenantInfo) => {
    tenantInfo.value = { ...value }
  }

  // 合并更新租户信息（有则更新，无则新增）
  const upsertTenantInfo = (patch: Partial<TenantInfo>) => {
    tenantInfo.value = { ...tenantInfo.value, ...patch }
  }

  // 重置全局状态
  const resetTenantState = () => {
    tenantId.value = ""
    tenantInfo.value = getDefaultTenantInfo()
  }

  return {
    tenantId,
    tenantInfo,
    isReady,
    setTenantId,
    setTenantInfo,
    upsertTenantInfo,
    resetTenantState
  }
})

/**
 * @description 在 SPA 应用中可用于在 pinia 实例被激活前使用 store
 * @description 在 SSR 应用中可用于在 setup 外使用 store
 */
export function useTenantStoreOutside() {
  return useTenantStore(pinia)
}
```

## 推荐骨架（带持久化）

需要刷新后保留状态时，从 `@@/utils/local-storage` 引入工具函数 + 在 store 内 `watch` 自动同步：

```ts
import { getFooValue, setFooValue } from "@@/utils/local-storage"
import { pinia } from "@/pinia"

export const useFooStore = defineStore("foo", () => {
  // 初始化时从本地存储读取
  const value = ref<string>(getFooValue() || "")

  // 变更时自动写回本地存储
  watch(value, (v) => {
    setFooValue(v)
  })

  const setValue = (v: string) => {
    value.value = v
  }

  return { value, setValue }
})

export function useFooStoreOutside() {
  return useFooStore(pinia)
}
```

## 本仓库落点约定

- Store 文件统一放在 `src/pinia/stores`，文件名使用 kebab-case 与业务一致（如 `user.ts`、`tags-view.ts`）。
- 导入时优先使用别名路径：`@/pinia/stores/...`、`@/pinia`、`@@/utils/local-storage`。
- 仅在路由守卫、http 拦截器、工具函数等 setup 外场景使用 `useXxxStoreOutside`；组件 / `<script setup>` 中直接使用 `useXxxStore`。
- 若仅单个页面（如登录模块）使用，不要上升为全局状态，优先放在该页面私有的 `composables/` 目录。
- 本地存储一律走 `@@/utils/local-storage`，不要在 store 内直接调用 `localStorage.getItem` / `setItem`。
