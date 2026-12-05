# Changelog

All notable changes to `methodology-pack` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-12-06

### Changed
- 在 methodology-diagnosis 中新增“底层运行环境全链路核查与判别式证伪实验”检查节，要求新增绕行特性前先排查系统级拦截层并确保实验能区分备选假设。
- 在 methodology-architecture 中新增“存量状态升级与多运行模式边界核查”检查节，要求修改增量游标或窗口语义时同步校验带故障存量升级、实时增量与历史补算的一致性。
- 将测试夹具空转与凭记忆重写门禁命令纳入孵化观察，并针对未验宣称、短窗高频试错与门禁复用输出 3 项确定性硬化建议。
## [1.0.3] - 2026-12-05

### Changed
- 在 methodology-collaboration 中新增“跨环境迁移全量清点与确定性比对”检查节，要求迁移切换前对全量配置键值与附属扩展目录树执行自动化逐项差异比对。
- 在 methodology-architecture 中新增“批量机械改动与多代理并发拆分评估”检查节，明确小体量同构改动优先确定性批量处理、满足净收益门槛再并发拆分的工程标准。
- 经第一手证据核验排除 P-COLL-01 覆写误报噪声，维持 CORE.md 全部 12 条核心原则稳定不变，并针对多会话反复出现的未验证完成声明提出确定性门禁钩子加固建议。
## [1.0.2] - 2026-12-05

### Changed
- 在 methodology-verification 技能中新增“更新验收、环境隔离与远端调用止损”防线，覆盖更新后运行态日志核验、全局环境模拟前的安全不变量预检与远端连续超时快速熔断。
- 在 methodology-collaboration 技能中新增“长会话与上下文恢复后的显式约束保真”清单，防止长工具链或压缩恢复后偏离用户显式交互约定。
- 针对反复复现的盲目重试、表层验收、语言漂移与高风险测试沙箱失效问题，提出 4 项确定性钩子/脚本/CI 加固建议。
## [1.0.1] - 2026-12-04

### Changed
- 在 methodology-diagnosis 技能中补充“真实宿主运行时与容器边界预检”操作清单，防止凭开发态假设盲目修补。
- 在 methodology-verification 技能中补充“静默吞错、跨版本兼容与契约运行时解析”核验步骤，消除局部通过替代整体就绪的假阳性验收。
- 针对评分卡中 P-DIAG-01 与 P-VERF-01 的 harden 裁决，提出打包运行态冒烟校验、内容绑定门禁钩子及静默异常静态检查三项确定性固化建议。
## [1.0.0] - 2026-12-01

### Added
- Initial de-businessed universal engineering methodology seed pack.
- Always-on core charter (`CORE.md`) containing 12 structured cognitive principles (`P-GOAL-01`, `P-DIAG-01`, `P-DIAG-02`, `P-ARCH-01`, `P-ARCH-02`, `P-ARCH-03`, `P-KNOW-01`, `P-VERF-01`, `P-VERF-02`, `P-HEAL-01`, `P-SAFE-01`, `P-COLL-01`).
- Four progressive-disclosure playbooks compatible with `AGENTS.md` and `SKILL.md` (`skills.sh`) open standards:
  - `skills/methodology-diagnosis/SKILL.md`
  - `skills/methodology-architecture/SKILL.md`
  - `skills/methodology-verification/SKILL.md`
  - `skills/methodology-collaboration/SKILL.md`
- Machine-readable `manifest.json` tracking pack version, core budget limits, principle metadata, and skill catalog.
