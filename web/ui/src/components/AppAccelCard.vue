<script setup>
/* 按应用加速（默认关闭，高风险）：仅对勾选的、有独立服务账号的原生应用建立
 * UID 级透明代理，只劫持 GitHub 系域名；Docker 容器流量不受此规则约束。
 * 开启前必须在本机/手机安装 CA 证书，否则应用仅能直连（不断网）。 */
import { ref, onMounted, computed } from 'vue'
import { useMessage } from 'naive-ui'
import { api } from '../api'

const message = useMessage()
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

async function setEnabled(enabled) {
  if (busy.value) return
  if (enabled && !selected.value.length) { message.warning('请至少勾选一个应用'); return }
  busy.value = true
  try {
    const st = await api('/api/appaccel', {
      method: 'PUT',
      body: { enabled, selected_apps: enabled ? selected.value.slice() : [], ca_fallback: caFallback.value },
    })
    status.value = st
    message.success(enabled ? '已开启按应用加速' : '已关闭并撤销规则')
  } catch (e) { message.error(e.message) }
  finally { busy.value = false }
}

</script>

<template>
  <div class="card acc-card">
    <div class="acc-head">
      <div class="acc-title">
        <span>按应用加速</span>
        <span class="badge" :class="status?.enabled ? 'ok' : ''">{{ status?.enabled ? '已开启' : '未开启' }}</span>
      </div>
      <div class="acc-sub">仅对勾选的独立账号原生应用生效，只代理 GitHub 系域名；Docker 容器不受影响。</div>
    </div>

    <div class="acc-list">

      <div v-for="a in appsWithUID" :key="a.name" class="acc-item" @click="toggle(a.name)">
        <input type="checkbox" :checked="selected.includes(a.name)" @click.stop="toggle(a.name)" />
        <div class="acc-item-main">
          <div class="acc-item-name">{{ a.display_name || a.name }}</div>
          <div class="acc-item-sub">{{ a.name }} · uid {{ a.uid }}</div>
        </div>
      </div>
      <div v-if="!appsWithUID.length" class="acc-empty">未发现带独立服务账号的应用</div>
    </div>

    <label class="acc-opt">
      <input type="checkbox" v-model="caFallback" />
      <span>未装 CA 证书时回退直连（不断网）</span>
    </label>

    <div class="acc-actions">
      <button class="btn primary" :disabled="busy || status?.enabled" @click="setEnabled(true)">
        {{ busy ? '处理中…' : '应用并开启' }}
      </button>
      <button class="btn" :disabled="busy || !status?.enabled" @click="setEnabled(false)">关闭</button>
    </div>
    <div class="acc-note">开启前请在「证书」卡片安装 CA 证书；仅代理 GitHub 域名，其他网站直连。</div>
  </div>

</template>

<style scoped>
.acc-head { display: flex; flex-direction: column; gap: 4px; }
.acc-title { display: flex; align-items: center; gap: 8px; font-size: 15px; font-weight: 700; }
.acc-sub { font-size: 12px; color: var(--fg3); line-height: 1.5; }
.acc-list { display: flex; flex-direction: column; gap: 4px; margin-top: 12px; max-height: 240px; overflow-y: auto; }
.acc-item { display: flex; align-items: center; gap: 10px; padding: 8px 10px; border-radius: 10px; background: var(--card2); cursor: pointer; }
.acc-item:hover { background: var(--hover); }
.acc-item input { flex: none; accent-color: var(--accent); }
.acc-item-main { min-width: 0; flex: 1; display: flex; flex-direction: column; gap: 1px; }
.acc-item-name { font-size: 13px; font-weight: 600; }
.acc-item-sub { font-size: 11px; color: var(--fg3); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.acc-empty { font-size: 12px; color: var(--fg3); padding: 8px 0; }
.acc-opt { display: flex; align-items: center; gap: 8px; margin-top: 12px; font-size: 12px; color: var(--fg2); cursor: pointer; }
.acc-opt input { accent-color: var(--accent); }
.acc-actions { display: flex; gap: 8px; margin-top: 12px; }
.acc-actions .btn { flex: 1; }
.acc-note { margin-top: 10px; font-size: 11px; color: var(--fg3); line-height: 1.5; }

</style>
