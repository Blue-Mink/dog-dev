# PROGRESS — dog-dev 借鉴优化落地（RejectCode/失败分型/Range429/abort）

来源: work/ghpp/DOGDEV-SIMILAR-PROJECTS.md 第 8.4 节「值得做（低风险高收益）」4 项。
用户 2026-12-20 指令「分析一下值得借鉴的部分 优化落地部署测试」授权实现+部署+测试。

## 目标（4 项）
1. RejectCode 可解释选路：源被拒时记录原因码（disabled/scene_unsupported/cooldown/breaker_open），进诊断输出。
2. 失败分型：硬故障(connect/timeout_ttf/http_5xx/tls_verify)进熔断计数；软故障(client_abort/wrong_content)只降分不熔断。
3. Range 限流返 429 problem+json：Range 请求被限流时返 application/problem+json + Retry-After，避免 aria2 把 HTML 错误页写进分片。
4. abort 快速失败：可配置 deny-list 命中即快速失败（problem+json），省带宽省时间。

## 已完成
- [x] 读 section 8，确认 4 项「值得做」
- [x] 架构勘查：pool.Record/ShouldEvict、Ranked 静默跳过、failover 循环、commitHeld、trace、config、api 路由
- [x] 1. mirror: FaultKind + RecordFault（软故障不进 failStreak）
- [x] 2. proxy: 错误分型 classifyFault + 接入 RecordFault
- [x] 3. mirror/proxy: RejectCode + RankedWithRejects + 诊断输出
- [x] 4. proxy: Range 429 problem+json（修复 raw string 尾随字面 \n → 非法 JSON 的 bug）
- [x] 5. config: deny-list + 校验；engine: abort 快速失败
- [x] 6. 单测：pool_fault_test.go（mirror）+ borrow_features_test.go（proxy：abortMatch/writeProblemJSON/classifyFault）
      go test ./... 全绿；go vet ./... 全绿
- [ ] 7. 升版 + build-fpk.sh（干净树，先 commit）+ 装机 [设备] + 真机 A/B 验证

## 本轮新增/修改文件
- internal/mirror/pool.go: FaultKind/hard()/RecordFault/RejectCode/RankedWithRejects
- internal/proxy/engine.go: requestHost/abortMatch/writeProblemJSON/classifyFault/commitHeld 接入/Range429/abort 接入
- internal/config/config.go: AbortHosts 字段 + 校验 + normalize
- internal/api/server.go: 诊断输出 rejects
- internal/mirror/pool_fault_test.go（新）
- internal/proxy/borrow_features_test.go（新）

## 约束
- 不做：缓存资格判定（纯代理）、HEDGE（已有竞速）、Nginx 全站反代、HuggingFace。
- 构建脚本拒绝脏树（除非 --allow-dirty）；git 用 /usr/bin/git；go 用 /usr/bin 优先。
- 发布（GitHub/FnDepot）需用户另行授权，本任务只做代码+测试+构建+装机验证。
- 装机前备份 @appconf/@appdata；升级走 stop→uninstall→install-fpk→start。
- 注意：build-fpk.sh 默认 VERSION=1.1.6，构建必须显式 FPK_VERSION=x.y.z。

## 历史
- 上一任务 P0 TLS SNI 伪装（FakeSNI opt-in）已完成并读档（见 fakesni_edgecase_test.go / fakesni_ab_test.py）。
