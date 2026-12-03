# Changelog

All notable changes to `methodology-pack` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
