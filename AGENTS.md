# SRU 学习仓库

本仓库提供 ETH 的 `rsl_rl` 实现。Go2 Air + D435i 的仿真配置、奖励、相机参数和启动脚本位于同级的 `sru-navigation-sim`。环境版本见该仓库的 `environment/`，服务器适配步骤见其 `SERVER_SETUP_PROMPT.md`。

## 复现和验证

- 复现基点为上游提交 `760e7b154deb08117fd6cf5e0c0daa32bc02ef3d`。环境迁移时保留原始 SRU、PPO、MDPO 和采样流程。
- 用 [README](README.md) 中的独立测试环境，或已有的兼容 Python，在本仓库执行 `python -m pytest -q tests`。这组测试只覆盖学习库。
- 联合验证从仿真仓库执行 `bash run.sh check`，检查实际导入的 `rsl_rl` 位于本仓库。使用 `bash run.sh dev` 做两轮最小训练。优先使用项目级路径和依赖，保留服务器上其他项目的环境。
- 保留 [许可证](LICENSE)、[依赖许可](licenses/) 和 [贡献者信息](CONTRIBUTORS.md)。本地训练记录和模型导出由 Git 忽略。
