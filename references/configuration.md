# OpenMontage 环境变量配置指南

本指南按用途分组说明 `OpenMontage` 仓库 `.env.example` 中出现的全部环境变量。技术标识符、命令、URL 与变量名保留英文，说明文字使用中文。

## 通用约定

- 所有取值示例都是短占位符（例如 `YOUR_KEY`），不是可用凭据。
- 产物中只保留变量名、占位符、创建入口、配置命令与验证方法；不保存真实密钥。需要时到对应提供方页面自行创建密钥并写入本地 `.env`。
- 术语：上游 / 提供方表示服务来源；创建密钥表示在提供方页面生成一串凭据；验证表示核对配置是否生效。
- 除特别标注外，密钥均为可选。按你打算使用的能力逐项填写即可；未填写的工具不会出现在能力菜单中，表现为该能力的 `configured` 计数偏低。

## 配置流程

```bash
cp .env.example .env
make setup
# 编辑 .env，按需填入下列变量
python -m backlot open <project-id>
```

变量是否设置可用只回显布尔值的命令核对，不会显示取值，详见“验证与排错”。

---

## 图像与视频网关（fal.ai）

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `FAL_KEY` | 统一网关密钥，覆盖 FLUX 图像、Google Veo、Kling、MiniMax 视频与 Recraft 图像 | 可选 | https://fal.ai/dashboard/keys 创建 | `YOUR_KEY` |
| `FAL_AI_API_KEY` | `FAL_KEY` 的别名，部分 SDK 或文档使用此名称，两者读其一即可 | 可选 | 与 `FAL_KEY` 同值，二选一 | `YOUR_KEY` |
| `ATLASCLOUD_API_KEY` | 聚合适配器复用的凭据，无需按具体模型单独配置（出现在复用说明中） | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |

## MiniMax 直连

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `MINIMAX_API_KEY` | MiniMax 上游直连，用于图像生成与 H3 / 旧版 Hailuo 视频生成 | 可选 | https://platform.minimax.io/user-center/basic-information/interface-key 创建 | `YOUR_KEY` |
| `MINIMAX_REGION` | 区域选择：`global`（默认）或 `cn` | 可选 | 直接填写枚举值 | `global` |
| `MINIMAX_BASE_URL` | 端点覆盖，通常留空，由 `MINIMAX_REGION` 决定 | 可选 | 留空或填自定义端点 | `YOUR_URL` |

## Replicate

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `REPLICATE_API_TOKEN` | Replicate 托管视频生成，使 Replicate 版 Seedance 与 fal.ai 路径并列可选 | 可选 | https://replicate.com/account/api-tokens 创建 | `YOUR_KEY` |

## Higgsfield

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `HIGGSFIELD_API_KEY` | Higgsfield Cloud 密钥，用于 `higgsfield_video` | 可选 | 在提供方控制台创建密钥 | `YOUR_KEY` |
| `HIGGSFIELD_API_SECRET` | 与上面配对的密钥片段 | 可选（成对） | 同上 | `YOUR_SECRET` |
| `HIGGSFIELD_KEY` | 合并形式 `key:secret`；设置它就不再设置上面两项 | 可选（三选一） | 由前两项拼接 | `YOUR_KEY` |

## Kling 直连

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `KLING_API_KEY` | Kling 上游密钥，开启视频、图像、TTS、数字人与唇形同步 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `KLING_API_BASE_URL` | 端点覆盖，留空时用 `https://api-singapore.klingai.com`，中国内地可用 `https://api-beijing.klingai.com` | 可选 | 直接填写端点 | `YOUR_URL` |

## Google

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `GOOGLE_API_KEY` | 一把密钥覆盖 Imagen 图像、Cloud TTS（700+ 声音、50+ 语言）与 Gemini Omni 视频（含对话式编辑，付费档） | 可选 | https://aistudio.google.com/apikey 创建 | `YOUR_KEY` |
| `GEMINI_API_KEY` | `GOOGLE_API_KEY` 的别名，两者同时设置时优先采用它 | 可选 | 与上面同值 | `YOUR_KEY` |
| `GOOGLE_APPLICATION_CREDENTIALS` | 服务账号 JSON 凭据文件路径，用于替代 key 的另一条路径 | 条件必需（走 Vertex AI 时） | 填本地 JSON 文件路径，见“本地路径类配置” | `YOUR_PATH` |
| `GOOGLE_CLOUD_PROJECT` | GCP 项目 ID，通过 Vertex AI 调用 Imagen 时需要 | 条件必需 | 在云控制台查看项目 ID | `YOUR_PROJECT_ID` |
| `GOOGLE_CLOUD_LOCATION` | Vertex AI 区域，默认 `us-central1` | 可选 | 填写区域名 | `YOUR_REGION` |

## 语音

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `ELEVENLABS_API_KEY` | ElevenLabs 旁白 TTS、音乐生成与音效 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `OPENAI_API_KEY` | OpenAI TTS 备选与 GPT Image 2 图像生成 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `XAI_API_KEY` | Grok 图像生成 / 编辑与 Grok 视频生成 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `DOUBAO_SPEECH_API_KEY` | 火山豆包语音 TTS（新控制台密钥） | 可选 | 在控制台创建密钥 | `YOUR_KEY` |
| `DOUBAO_SPEECH_VOICE_TYPE` | 默认豆包音色，例如 `zh_female_vv_uranus_bigtts` | 可选 | 填写音色标识 | `YOUR_VOICE` |
| `FISH_AUDIO_API_KEY` | fish.audio TTS（s1 / s2-pro / s2.1-pro，支持 `reference_id` 音色复刻） | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |

补充：Piper 本地语音不需要任何环境变量，通过 `pip install piper-tts` 安装即可离线使用。

## DashScope（阿里云百炼）

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `DASHSCOPE_API_KEY` | 通义图像生成（qwen-image-2.0-pro）、TTS（qwen3-tts-flash）与带词级时间戳的 ASR（qwen3-asr-flash-filetrans） | 可选 | https://dashscope.aliyun.com/ 创建 | `YOUR_KEY` |

## 腾讯混元（TokenHub）

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `TENCENT_TOKENHUB_API_KEY` | 腾讯混元图像与云端视频生成，经 TokenHub 以 Bearer 令牌方式调用 | 可选 | https://console.cloud.tencent.com/tokenhub 创建 | `YOUR_KEY` |

## 音乐

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `SUNO_API_KEY` | Suno 音乐生成，含完整歌曲、伴奏与任意流派 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |

## 视频生成

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `ARK_API_KEY` | 火山方舟直连 Seedance 2.0 / 2.5，值不含 `Bearer ` 前缀 | 可选 | https://console.volcengine.com/ark/region:cn-beijing/apiKey 创建 | `YOUR_KEY` |
| `ARK_SEEDANCE_MODEL` | 模型覆盖，例如 `doubao-seedance-2-5-260628` | 可选 | 需要时取消注释 | `YOUR_MODEL` |
| `ARK_BASE_URL` | 方舟端点覆盖 | 可选 | 需要时取消注释 | `YOUR_URL` |
| `ARK_CNY_PER_USD` | 美元换算汇率，默认约 7.2 | 可选 | 需要时取消注释 | `YOUR_RATE` |
| `HEYGEN_API_KEY` | HeyGen 统一网关，覆盖 VEO、Sora、Runway、Kling、Seedance，同时用于 Avatar V 数字人形象 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `LTX_API_KEY` | LTX-2.5 Fast / Pro 异步视频接口 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `PIKA_API_KEY` | Pika H3 Flex，支持文本、首尾帧、参考转视频并带原生音频 | 可选 | https://dev.pika.art 创建；预付费，无免费额度 | `YOUR_KEY` |
| `RUNWAY_API_KEY` | Runway Gen-4 直连，作为 fal.ai 路由之外的选择 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `VOLC_ACCESSKEY` | 火山即梦视频生成的 Access Key，配合 HMAC-SHA256 V4 签名 | 可选 | https://console.volcengine.com/iam/keymanage 创建 | `YOUR_KEY` |
| `VOLC_SECRETKEY` | 与 `VOLC_ACCESSKEY` 配对的 Secret Access Key | 可选（成对） | 同上 | `YOUR_SECRET` |
| `VIDEO_GEN_LOCAL_ENABLED` | 设为 `true` 启用本地视频生成，需要 GPU 与 diffusers | 可选 | 直接填写布尔值 | `true` |
| `VIDEO_GEN_LOCAL_MODEL` | 本地模型名：`wan2.2-ti2v-5b`、`wan2.1-1.3b`、`wan2.1-14b`、`hunyuan-1.5`、`ltx2-local`、`cogvideo-5b` | 条件必需（启用本地时） | 填写模型标识 | `YOUR_MODEL` |
| `MODAL_LTX2_ENDPOINT_URL` | Modal 自托管 LTX-2 端点 | 可选 | 填写自托管端点 | `YOUR_URL` |
| `COMFYUI_SERVER_URL` | ComfyUI 服务地址覆盖，默认本机 `localhost:8188` | 可选 | 填写服务地址 | `YOUR_URL` |
| `COMFYUI_VIDEO_SERVER_URL` | 视频用 ComfyUI 服务地址覆盖 | 可选 | 填写服务地址 | `YOUR_URL` |

补充：ComfyUI 合作节点仍需网络连通与账户额度，相关会话需事先建立。

## 素材库

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `PEXELS_API_KEY` | Pexels 库存视频与图片（免费） | 可选 | 在提供方开发者页面创建免费密钥 | `YOUR_KEY` |
| `PIXABAY_API_KEY` | Pixabay 库存视频与图片（免费） | 可选 | 在提供方开发者页面创建免费密钥 | `YOUR_KEY` |
| `UNSPLASH_ACCESS_KEY` | Unsplash 库存图片（免费开发者密钥） | 可选 | 在提供方开发者页面创建免费密钥 | `YOUR_KEY` |

## 分析

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `HF_TOKEN` | HuggingFace 令牌，用于转录器中的说话人分离 | 可选 | 在提供方页面创建 | `YOUR_KEY` |
| `AZURE_SPEECH_KEY` | Azure AI Speech 密钥，一把覆盖 `azure_stt` 与 `azure_tts` | 可选 | 在云控制台创建 | `YOUR_KEY` |
| `AZURE_SPEECH_REGION` | Azure Speech 区域，与上面密钥配对 | 可选（成对） | 填写区域名 | `YOUR_REGION` |
| `AZURE_SPEECH_ENDPOINT` | 自定义 STT 端点，设置后覆盖区域配置 | 可选 | 需要时取消注释 | `YOUR_URL` |
| `AZURE_TTS_ENDPOINT` | 自定义 TTS 主机，例如 `https://<region>.tts.speech.microsoft.com` | 可选 | 需要时取消注释 | `YOUR_URL` |

补充：本地 faster-whisper 转录与 Piper TTS 仍是默认离线路径。

## 2026 年 9 月模型更新

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `IDEOGRAM_API_KEY` | Ideogram 4.5 直连生成 / 编辑、精确编辑与报价预览 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `CARTESIA_API_KEY` | Cartesia Sonic 3.6 语音（接口版本 2026-08-14） | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `INWORLD_API_KEY` | Inworld TTS-2 / Flash，填入门户签发的 Base64 凭据；适配器会追加 Basic 头，请勿二次编码 | 可选 | 在提供方门户创建 | `YOUR_KEY` |
| `QWEN_IMAGE_21_PATH` | 本地 Qwen Image 2.1 权重目录，已下载为 Diffusers 模型目录 | 可选 | 填本地目录，见“本地路径类配置” | `YOUR_PATH` |

## 2026 年 10 月 23 日提供方更新

| 变量 | 用途 | 必需程度 | 创建入口 / 配置方式 | 示例占位值 |
|---|---|---|---|---|
| `BFL_API_KEY` | Black Forest Labs 相关能力 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `BRIA_API_TOKEN` | BRIA 相关图像能力 | 可选 | 在提供方页面创建 | `YOUR_KEY` |
| `MISTRAL_API_KEY` | Mistral 相关能力 | 可选 | 在提供方页面创建密钥 | `YOUR_KEY` |
| `MAI_ENDPOINT` | Foundry 资源来源地址 | 可选 | 填写端点 | `YOUR_URL` |
| `MAI_API_KEY` | Foundry 资源密钥 | 可选 | 在云控制台创建 | `YOUR_KEY` |
| `MAI_IMAGE_DEPLOYMENT` | 图像部署名 | 可选 | 填写部署名 | `YOUR_DEPLOYMENT` |
| `MAI_IMAGE_MODEL` | 声明的图像模型标识 | 可选 | 填写模型标识 | `YOUR_MODEL` |
| `MAI_TRANSCRIBE_DEPLOYMENT` | 转录部署名 | 可选 | 填写部署名 | `YOUR_DEPLOYMENT` |

复用说明（无需独立变量）：GPT Image 2.5 复用 `OPENAI_API_KEY`；Gemini Pro image / 3.8 TTS / Lyria 3.5 复用 Google 凭据；聚合适配器复用 `FAL_KEY`、`ATLASCLOUD_API_KEY`、`REPLICATE_API_TOKEN`；MAI 语音复用 `AZURE_SPEECH_KEY` / `AZURE_SPEECH_REGION`；HeyGen 原生与目录语音复用 `HEYGEN_API_KEY`，Grok 语音复用 `XAI_API_KEY`；Eleven 旁白 / 配乐 / 实时能力复用 `ELEVENLABS_API_KEY`。

---

## 零密钥可用路径

不填写任何密钥也能产出成片，开箱配置由 `make setup` 提供：

| 能力 | 工具 | 说明 |
|---|---|---|
| 旁白 | Piper TTS | 免费离线文本转语音，`pip install piper-tts` |
| 开源影像素材 | Archive.org + NASA + Wikimedia Commons | 开放档案、教育媒体与纪录片素材 |
| 额外素材 | Pexels + Pixabay + Unsplash | 免费库存影像与图片，开发者密钥可免费创建 |
| 合成（React） | Remotion | 图片场景弹簧动画、文字 / 数据卡片、图表、词级字幕、数字人开口 |
| 合成（HTML/GSAP） | HyperFrames | 动态排版、产品短片、网站转视频、绑定 SVG 角色动画 |
| 后期 | FFmpeg | 编码、字幕烧录、混音、调色 |
| 字幕 | 内置 | 带词级时间轴的自动字幕 |

两条近乎免费的路径：

- 基于图像的视频：Piper 配音 + 图像视觉 + Remotion 动画化。
- 真实素材视频：纪录片蒙太奇流水线从 Archive.org、NASA、Wikimedia Commons 及可选的免费源构建支持 CLIP 检索的语料库，再剪辑真实动态影像。提示词中可写明“纪录片蒙太奇”“音画诗”“素材拼贴”，并强调“只使用真实素材”。

运行时在提案阶段选择 `render_runtime`，并在 `edit_decisions` 中锁定；Remotion 与 HyperFrames 都可用时应同时列出再定。详见 `skills/core/hyperframes.md`。

## 本地路径类配置

以下变量填的是路径或本地端点而非密钥，绝对路径或项目相对路径均可：

| 变量 | 指向 | 说明 |
|---|---|---|
| `GOOGLE_APPLICATION_CREDENTIALS` | 服务账号 JSON 凭据文件 | 与 `GOOGLE_CLOUD_PROJECT` 配合走 Vertex AI |
| `QWEN_IMAGE_21_PATH` | 本地 Qwen Image 2.1 权重目录 | Diffusers 模型目录 |
| `WAV2LIP_PATH` | 克隆的 Wav2Lip 仓库路径 | 唇形同步 |
| `SADTALKER_PATH` | 克隆的 SadTalker 仓库路径 | 数字人形象动画 |
| `COMFYUI_SERVER_URL` | ComfyUI 服务地址 | 默认 `localhost:8188` |
| `COMFYUI_VIDEO_SERVER_URL` | 视频用 ComfyUI 服务地址 | 覆盖默认服务 |
| `MODAL_LTX2_ENDPOINT_URL` | Modal 自托管 LTX-2 端点 | 远程本地模型 |
| `MINIMAX_BASE_URL` / `KLING_API_BASE_URL` / `ARK_BASE_URL` | 各家端点覆盖 | 通常留空 |
| `AZURE_SPEECH_ENDPOINT` / `AZURE_TTS_ENDPOINT` | 自定义 STT / TTS 主机 | 覆盖区域默认值 |

## 验证与排错

1. 环境准备：运行 `make setup`；无 `make` 时按仓库说明手动安装依赖并 `cp .env.example .env`。
2. 打开看板：`python -m backlot open <project-id>`。看板是观察者，命令失败不阻断生产流程。
3. 能力核对：`python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.provider_menu_summary(), indent=2))"`。输出中的 `capabilities[]` 给出每类能力的 `configured / total` 与提供方列表；`setup_offers[]` 列出只需一个环境变量即可启用的工具；`runtime_warnings[]` 需原样关注。
4. 变量检查（只回显是否设置，不显示取值）：`python -c "import os; ks=['FAL_KEY','GOOGLE_API_KEY','DASHSCOPE_API_KEY']; print({k: bool(os.getenv(k)) for k in ks})"`。
5. 常见问题：某工具未出现在菜单中，通常是对应密钥未填写或端点不可达；提示缺少项目 ID 时补 `GOOGLE_CLOUD_PROJECT`；本地模型不可用需检查 GPU 与 `VIDEO_GEN_LOCAL_ENABLED`；渲染运行时被锁定却不可用时先处理阻塞再继续，不要静默换引擎。

---

## 安全规则

- 不在产物中保存真实密钥；文档与交付物只保留变量名、占位符、创建入口、配置命令与验证方法。
- 真实凭据只写在本地 `.env`，并按提供方页面指引轮换。
- 示例占位值（如 `YOUR_KEY`）不可直接用于调用。
