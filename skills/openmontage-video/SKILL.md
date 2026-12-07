---
name: openmontage-video
display_name: 视频制作引擎编排
display_name_en: OpenMontage Video Engine Orchestration
description: 编排 OpenMontage 完整引擎，完成视频需求研究、脚本分镜、素材准备、剪辑合成、质量门禁和环境配置。
description_zh: 编排 OpenMontage 完整引擎，完成视频需求研究、脚本分镜、素材准备、剪辑合成、质量门禁和环境配置。
description_en: Orchestrates the OpenMontage engine across research, scripting, scene planning, asset preparation, composition, quality gates and environment setup.
version: 1.0.0
author: shuangquanH
---

# 视频制作引擎编排

本技能用于把用户的视频需求路由到合适的阶段。先读取 [配置指南](../../references/configuration.md)，确认零密钥路径或已配置能力；再读取 [引擎说明](../../vendor/openmontage/AGENT_GUIDE.md)，按完整文件中的流水线定义执行。

## 阶段路由

1. 需求澄清：主理人登记硬约束清单，明确交付物、时长、格式、素材边界、预算和禁止事项。
2. 研究与提案：研究策划成员整理来源、参考视频和差异化创意。
3. 脚本与场景：脚本分镜师输出脚本、旁白、字幕与场景计划。
4. 素材准备：视觉素材师选择供应方、记录成本、生成或检索素材。
5. 剪辑合成：剪辑合成师编排 Remotion、HyperFrames 与 FFmpeg 流程。
6. 质量与预算：质量与预算官执行预合成验证、渲染后核对和成本记录。

## 强制要求

- 对参考文件必须完整读取，不得只读预览。
- 每阶段先回传摘要再展开细节，单阶段输出遵守体量上限。
- 门禁未满足不得进入下一阶段；返工达到轮次上限时停止并回传阻塞说明。
- 代码与配置调整采用增量实现，禁止擅自重构上游结构。
- 不回显任何密钥取值；产物内只保留短占位符与创建入口。
