<script setup>
/* 按应用加速（默认关闭，高风险）：仅对勾选的、有独立服务账号的原生应用建立
 * UID 级透明代理，只劫持 GitHub 系域名；Docker 容器流量不受此规则约束。
 * 开启前必须在本机/手机安装 CA 证书，否则应用仅能直连（不断网）。 */
import { ref, onMounted, computed } from 'vue'
import { useMessage, useDialog } from 'naive-ui'
import { api } from '../api'

const message = useMessage()
const dialog = useDialog()

const status = ref(null)
const selected = ref([])
const caFallback = ref(true)
const busy = ref(false)

async function load() {
  try {
    const st = await api('/api/appaccel')
    status.value = st
    selected.value = (st.selected_apps || []).slice()
    caFallback.value = st.ca_fallback !== false
  } catch (e) { message.error(e.message) }
}
onMounted(load)

const appsWithUID = computed(() => (status.value?.apps || []).filter((a) => a.has_uid))

function toggle(name) {
  const i = selected.value.indexOf(name)
  if (i >= 0) selected.value.splice(i, 1)
  else selected.value.push(name)
}

function apply() {
  if (busy.value) return
  if (!selected.value.length) { message.warning('请至少勾选一个应用'); return }
  dialog.warning({
    title: '开启按应用加速',
    content: `将对 ${selected.value.length} 个应用的 HTTPS 流量做透明代理（仅 GitHub 系域名）。` +
      '请确认这些应用已信任本机 CA 证书；未信任时会自动降级为直连，不会断网。' +
      '此操作会改写系统 nat 规则，关闭或停止应用时自动撤销。是否继续？',
    positiveText: '确认开启',
    negativeText: '取消',
    onPositiveClick: async () => {
      busy.value = true
      try {
        const st = await api('/api/appaccel', {
          method: 'PUT',
          body: { enabled: true, selected_apps: selected.value.slice(), ca_fallback: caFallback.value },
        })
        status.value = st
        message.success('已开启按应用加速')
      } catch (e) { message.error(e.message) }
      finally { busy.value = false }
    },
  })
}

function disable() {
  if (busy.value) return
  dialog.warning({
    title: '关闭按应用加速',
    content: '将立即移除所有透明代理规则（不影响应用正常联网）。是否继续？',
    positiveText: '确认关闭',
    negativeText: '取消',
    onPositiveClick: async () => {
      busy.value = true
      try {
        const st = await api('/api/appaccel', { method: 'PUT', body: { enabled: false, selected_apps: [] } })
        status.value = st
        message.success('已关闭并撤销规则')
      } catch (e) { message.error(e.message) }
      finally { busy.value = false }
    },
  })
}
</script>

<template>
  <section class="card">
    <div class="card-head">
      <h2>按应用加速（实验性）</h2>
      <span class="muted small">{{ status?.rules_active ? '规则已生效' : '未启用' }}</span>
    </div>
    <div class="card-body">
      <p class="notice warn">
        仅对勾选的原生应用（有独立服务账号）生效，Docker 容器流量不受此规则约束。
        只加速 GitHub 系域名（github.com / raw / api / codeload / gist 等），其余流量原样透传。
        开启前请先在手机/电脑安装本机 CA 证书；未信任时按「证书降级」策略自动走直连，不会断网。
      </p>

      <p v-if="!appsWithUID.length" class="notice">未发现可加速的应用（无独立服务账号）。</p>
      <div v-else class="app-grid">
        <label v-for="a in appsWithUID" :key="a.name" class="check">
          <input type="checkbox" :checked="selected.includes(a.name)" @change="toggle(a.name)" />
          {{ a.display_name || a.name }} <span class="muted small">（UID {{ a.uid }}）</span>
        </label>
      </div>

      <label class="check"><input type="checkbox" v-model="caFallback" /> 证书未信任时降级为直连（推荐，避免断网）</label>

      <div class="row" style="margin-top:12px">
        <button class="btn primary" :disabled="busy || !selected.length" @click="apply">{{ busy ? '处理中…' : '应用并开启' }}</button>
        <button class="btn" :disabled="busy || !status?.enabled" @click="disable">关闭并撤销规则</button>
        <button class="btn" @click="load">刷新</button>
      </div>

      <p v-if="status?.note" class="notice">{{ status.note }}</p>
    </div>
  </section>
</template>

<style scoped>
.app-grid { max-height: 260px; overflow: auto; padding: 4px 2px; }
</style>
