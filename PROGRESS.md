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

## 验证
- go test ./... 全绿（appaccel 15 项：SNI 解析/宿主范围/UID 规则/幂等/回滚/Purge/默认关闭）
- go build ./... 通过；vite build 通过（static 更新）
- 待：构建 FPK 1.3.21 + 装机（功能默认关）+ 生产零影响冒烟

## 版本
- 当前设备 1.3.20；目标 1.3.21
- 构建显式 FPK_VERSION=1.3.21；git 用 /usr/bin/git；干净树守卫

## 待用户确认
- 真机启用（勾选应用 + 装 CA + 建链）需用户显式同意（高风险，会改写系统 nat）
