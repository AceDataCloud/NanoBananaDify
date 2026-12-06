<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Nano Banana Dify 插件

用提示词生成 Nano Banana 图片，或结合参考图和文字指令编辑图片。**Nano Banana** 是 Ace Data Cloud 的独立集成。Ace Data Cloud 未声称与 Google 存在隶属关系或获得背书。

[English](README.md) · [服务和价格](https://platform.acedata.cloud/services/44fa6ed2-1ad1-4c7e-a8bd-30002728c0d1?utm_source=github&utm_medium=referral&utm_campaign=evergreen) · [下载工作流](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/main/docs/quickstart.dify.yml)

## 1. 安装插件

### 从 Dify Marketplace 安装

在 Dify Marketplace 打开 [Nano Banana](https://marketplace.dify.ai/plugin/acedatacloud/nano-banana)，选择 **Install（安装）** 和目标工作区。 在插件列表中按发布者 `acedatacloud` 和插件 ID `nano-banana` 找到该条目。

### 本地安装

若工作区允许安装本地包，从 [GitHub Releases](https://github.com/AceDataCloud/NanoBananaDify/releases/latest) 下载 `.difypkg`。在 Dify 选择 **Plugins → Install Plugins → Local Package**，上传下载的文件。

插件需要能通过 HTTPS 访问 `api.acedata.cloud`。

## 2. 获取能调用该服务的 API Key

1. 登录 [Ace Data Cloud → 我的应用](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。
2. 找到 **通用应用**。若没有这个卡片，点击 **初始化通用应用**。通用应用 Key 可用于账号有权使用的多个服务；服务专用 Key 仅限对应服务。首次运行前，检查 **Nano Banana** 的调用权限、余额和当前价格。
3. 如果 **通用应用** 卡片上没有 Key，先点击 **创建 API Key**。然后点击图中 **①复制** 使用当前 Key；要给 Dify 单独创建一个 Key，点击 **②管理密钥**，再点右上角 **创建**。

![复制已有Key或打开管理密钥](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/get-api-key-en.png)

4. 为单独创建的 Key 填名称，例如 `Dify`，按需设置用量、过期时间和 API 限制，点击 **创建**，再从列表或应用页复制 Key。如果启用了 **Allowed APIs / 允许的 API**，应同时包含本例所需的生成和任务查询接口：`/nano-banana/images`, `/nano-banana/tasks`。

![创建独立的Dify凭据](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/create-api-key-en.png)

Dify 只粘贴复制出的 Token 字符串，不加 `Bearer `、引号或截图中的遮挡字符。不要用 `platform-...` 一类平台管理 Token 代替调用服务的 API Key。首次运行前确认服务权限和余额。

## 3. 在 Dify 中保存凭据

1. 进入 **Integrations → Tools → Tool Plugin → Nano Banana**。
2. 点击 **API Key Authorization Configuration（API Key 授权配置）**。如果已有凭据，先点 **1 Authorization**，再进入配置。
3. **Authorization Name（授权名称）**填写 `Ace Data Cloud`；**Ace Data Cloud Bearer Token** 填刚复制的 Key。
4. 选择谁可以使用该凭据，点 **Save（保存）**。不要把 Key 放进提示词或导出的工作流。

![Dify工具授权窗口](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/02-authorize.png)

## 4. 创建最小工作流并填参数

打开 **Studio（工作室）→ Create from Blank（从空白创建）→ Workflow（工作流）**，输入名称。点击节点旁的 **+** 添加 Tool，在本插件下选择准确的工具名称。按顺序拖动节点右侧连接点：

**Start → Nano Banana Generate Image（Nano Banana 生成图片） → Nano Banana Retrieve Task（查询任务） → Output**。

把生成节点重命名为 **Nano Banana**，查询节点命名为 **Retrieve completed task**，方便在输出节点识别两步。首跑先用固定参数，Start 不用加输入。生成节点的 **Retry on Failure（失败重试）**保持关闭。

选中生成/调用节点，按表填写；没有列出的可选参数先留空。

| Dify 字段 | 首跑值 |
|---|---|
| 模型 (`model`) | `nano-banana-2-lite` |
| 分辨率 (`resolution`) | `1K` |
| 画面比例 (`aspect_ratio`) | `1:1` |
| 图片数量 (`count`) | `1` |

**提示词** (`prompt`):

```text
A single teal ceramic cube on a plain cream background, studio product photograph, no text.
```

编辑图片时选择 **Nano Banana Edit Image**，参考图片链接填 JSON 数组，例如 `["https://your-domain.example/input.png"]`，再描述需要的修改。示例域名不是可用素材，必须换成自己的可访问图片；不同模型变体分别核对权限与价格。

源码版本 0.0.7 的编辑工具默认留空 **画面比例**，保留第一张参考图的比例；已保存工作流中显式选择的比例会继续生效。`nano-banana`、`nano-banana-2-lite` 及各自的 `:official` 变体仅支持 `1K`，不兼容的分辨率会在提交前报错。生成工具的默认值不变。生成或编辑时可明确选择 `auto`，由 API 根据提示词判断宽高比。请核对已安装版本。

## 5. 绑定同一个任务并等待结果

选中 **Nano Banana Retrieve Task**。在 **Task ID（任务 ID）**框点击变量选择器（或输入 `/`），选择 **Nano Banana → task_id**。必须选生成节点的输出变量，不能把变量名称作为普通文字输入。**Wait up to seconds（最长等待秒数）**填 `240`，本例 Trace ID 留空。

选中 **Output**，点击 **+** 添加以下输出，并从 **Retrieve completed task** 节点选择对应变量：

| 输出名称 | 查询节点变量 | 类型 |
|---|---|---|
| status | status | String |
| success | success | Boolean |
| task_id | task_id | String |
| media_urls | media_urls | Array[String] |
| result | result | Object |

![绑定任务查询输出](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/0a120a8eaa6165871c166655e2af2e6a9e8abf00/_assets/tutorial/05-output.png)

点击 **Test Run → Start Run**。如果 240 秒内未生成完，返回 `status=pending` 是正常情况。**不要重跑整个工作流**，否则会再次提交生成。复制已有 task_id，另建 **Start → Nano Banana Retrieve Task → Output**，Task ID 填原来的值，等待填 0 或 240；只查询这个任务，直到 `status=succeeded` 且 `success=true`，再打开 `media_urls` 中的链接。Dify 流程绿色成功不等于服务任务已经完成。

## 6. 检查预期输出

完成后结果形态如下；示例 URL 只说明字段位置，要使用你自己返回的链接：

```json
{
  "status": "succeeded",
  "success": true,
  "media_urls": [
    "https://.../result.png"
  ]
}
```

2026年10月11日通过官方 Marketplace 安装0.0.2后，在真实Dify工作流生成成功并返回1024×1024图片。你的任务ID和链接会不同。

0.0.3 在生成和编辑中增加 `nano-banana-2.1`，在 **Model** 中选择，支持 1K、2K、4K。默认仍为 `nano-banana-2-lite`；切换前核对当前计费。

[下载可导入工作流](https://github.com/AceDataCloud/NanoBananaDify/raw/refs/heads/main/docs/quickstart.dify.yml)。先安装插件，再到 Studio 导入并配置自己的凭据。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| 授权失败、401/403 | 重新复制完整 API Token，去掉 `Bearer `；检查服务权限、余额、过期时间和允许的 API。 |
| 参数错误、400 | 核对模型、分辨率与宽高比组合；编辑时选择 Nano Banana Edit Image 并填写参考图 URL。 |
| `pending` / 媒体列表为空 | 继续查原任务 ID，不重新生成。 |
| 429 限流 | 稍后再试并降低并发；不要打开付费生成的自动重试。 |
| 超时、5xx、任务失败 | 先看原任务与请求历史，再决定是否重提；联系支持只提供 task_id/trace_id，不提供 Key。 |
| 链接打不开 | 先确认任务最终成功，再检查 Dify 服务器/浏览器是否能访问返回的链接。 |

## 隐私、费用与支持

插件免费，API 按当前服务价格计费。插件把所选输入与凭据发送至 `api.acedata.cloud`，凭据由 Dify 保存；详见[隐私说明](https://github.com/AceDataCloud/NanoBananaDify/blob/main/PRIVACY.md)。只提交有权处理的内容。

[源码](https://github.com/AceDataCloud/NanoBananaDify) · [问题反馈](https://github.com/AceDataCloud/NanoBananaDify/issues) · dev@acedata.cloud · [高级功能](https://github.com/AceDataCloud/NanoBananaDify/blob/main/CAPABILITIES.md)。开发、品牌来源和验证材料位于源码仓库，不影响以上首跑步骤。
