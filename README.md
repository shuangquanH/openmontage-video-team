# 视频制作专家团

本专家团把 OpenMontage 完整引擎作为视频制作工作台，由六类角色协作完成研究、提案、脚本、场景规划、资产生成、剪辑合成、质检与成本控制。主理人负责需求澄清、阶段调度、门禁把关和阶段摘要回传。

## 包含内容

- `agents/`：六类成员的职责、工作流程和输出规范。
- `references/configuration.md`：环境变量、免费素材源、本地依赖和排错说明。
- `skills/openmontage-video/SKILL.md`：引擎调用入口与阶段路由。
- `vendor/openmontage/`：上游完整引擎源码、流水线定义、技能资料、工具脚本和原始许可文件。

## 使用方式

1. 阅读 [配置指南](references/configuration.md)，按需要填写本地 `.env`。
2. 按 [引擎入口](skills/openmontage-video/SKILL.md) 的阶段路由发起需求。
3. 主理人核对硬约束清单后，依次调度研究、脚本、素材、剪辑和质量成员。
4. 如需执行本地渲染，先在引擎目录准备 Python、Node.js、FFmpeg、Remotion 与 Piper 环境。

## 零密钥路径

不填写任何密钥时，仍可围绕 Piper TTS、Archive.org、NASA、Wikimedia Commons、Remotion、HyperFrames 与 FFmpeg 规划并执行视频制作流程。Pexels、Pixabay、Unsplash 的开发者密钥可自行创建后填入，用于扩展素材来源。

## 许可与边界

上游源码采用 AGPLv3 许可，原始许可文件保留在 `vendor/openmontage/LICENSE`。集成层文档和配置指南为中文新增内容。产物不保存真实密钥，只保留变量名、短占位符、创建入口、配置命令和验证方法。
