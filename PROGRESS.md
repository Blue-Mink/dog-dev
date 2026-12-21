# PROGRESS — dog-dev 按应用加速（B 方案优化版）落地

用户 2026-12-20 指令「按你的最优方案来优化完善」= 授权实现。

## 方案（全部默认关闭，生产零影响）
- P0 底座：/api/apps 应用发现（appcenter-cli list + UID 解析）✅
- P1 透明入口：SNI 嗅探 + SO_ORIGINAL_DST + 非 GitHub 无差别透传 ✅
- P2 规则引擎：DOGDEV_APPS 独立链 + UID REDIRECT + 幂等重建 + 失败回滚 + 紧急撤销 ✅
- P3 CA 降级：MITM 失败/未信任 → 直连透传，绝不断网 ✅
- P4 前端：设置页「按应用加速」卡片（勾选/开关/风险提示）✅

## 安全不变量
- 默认关闭：NewManager 不碰 iptables；无勾选或 enabled=false 不建链不启监听
- 只劫持 GitHub 系域名（SNI 判定），其余原样透传（可离线测）
- 先起监听再建规则；撤规则先于关监听；失败全程回滚
- Stop 时 Purge 整链；Docker 容器无 UID 不匹配、UI 明说
- 直接复用 e.serveMITM（CA 签发/竞速/统计全继承）

## 验证（2026-12-20 完成）
- go test ./... 全绿（appaccel 15 项：SNI 解析/宿主范围/UID 规则/幂等/回滚/Purge/默认关闭）
- go build ./... 通过；vite build 通过（static 更新）
- 双架构 FPK 构建：x86 `8b438717…` / arm `e4a2f6ac…`；fpk.py inspect errors=0
- 装机（RPC uninstall 绕过卸载向导，wizard_data_action=keep）：完成

## 版本（已落地）
- 设备已装 **1.3.21**（manifest 1.3.21 / running / 三方二进制 md5 `91d8d868…` 一致）
- 备份 `/vol1/dogdev-conf-pre1321-20261220182107.yaml`；端口 37710/37717
- 默认关闭冒烟：`enabled:false`、`rules_active:false`、37712 未监听、DOGDEV_APPS 链 0 条、GET/PUT `/api/appaccel` 200、`/api/apps` 内置列表可用、console 200、无启动错误
- git：P0–P4 两提交 `2b3626e` + `57e7b94`；未 push（Gitea/GitHub 发布待用户）

## 待用户确认
- 真机启用（勾选应用 + 装 CA + 建链）需用户显式同意（高风险，会改写系统 nat）
- 发布（Gitea/GitHub/FnDepot）需用户授权 + 新 PAT（旧 [旧PAT] 已 401）
