<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Nano Banana for Dify

Generate a Nano Banana image from a prompt or edit an image using a reference and an instruction. **Nano Banana** is an independent integration. Ace Data Cloud claims no affiliation with or endorsement by Google.

[Simplified Chinese](README_zh_Hans.md) · [Service and pricing](https://platform.acedata.cloud/services/44fa6ed2-1ad1-4c7e-a8bd-30002728c0d1?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

> **Generate your first image.** Install the plugin and configure your Ace API key. [Import the example workflow](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/v0.1.3/docs/quickstart.dify.yml) in Studio, select your credential, and choose **Test Run**. Open the image link in `media_urls`. If the task is pending, look up the original `task_id`.

## 1. Install

### Install from Dify Marketplace

Open [Nano Banana](https://marketplace.dify.ai/plugin/acedatacloud/nano-banana) in Dify Marketplace, select **Install**, and choose your workspace. In the plugin list, look for publisher `acedatacloud` and plugin ID `nano-banana`.

### Install a local package

If your workspace allows local packages, download the `.difypkg` from [GitHub Releases](https://github.com/AceDataCloud/NanoBananaDify/releases/latest). In Dify, choose **Plugins → Install Plugins → Local Package** and upload the file.

The plugin needs outbound HTTPS access to `api.acedata.cloud`.

## 2. Get an API key with the correct access

1. Sign in at [Ace Data Cloud → Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen).
2. Find **General Application**. If it is missing, choose **Initialize General Application**. Its API key can access multiple services your account is entitled to use. A service-specific key is limited to that service. Before the first run, check **Nano Banana** access and current pricing and balance.
3. If the **General Application** card shows no key, select **Create API Key** first. Then click the copy icon marked **1** below to reuse the selected key. To create a separate Dify key, click **Manage Keys** marked **2**, then **Create**.

![Copy an existing API key or open Manage Keys](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/get-api-key-en.png)

4. For a separate key created through **Manage Keys**, give it a name, such as `Dify`. Set expiration and usage/API restrictions only as needed, then click **Create**. Return to the key list or application card and copy the key. If **Allowed APIs** is enabled, include both the generation and task-query APIs used here: `/nano-banana/images`, `/nano-banana/tasks`.

![Create an optional separate key](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/create-api-key-en.png)

Copy only the token string. Do not add `Bearer `, quotation marks, or the screenshot's redacted characters. A platform management token (for example, a `platform-...` token) is not the generation API key this plugin expects. Confirm service access and a sufficient balance before the first run.

## 3. Authorize Nano Banana in Dify

1. Open **Integrations → Tools → Tool Plugin → Nano Banana**.
2. Click **API Key Authorization Configuration**. If an authorization already exists, click **1 Authorization** first, then the configuration button.
3. Enter an **Authorization Name**, such as `Ace Data Cloud`, and paste the copied token into **Ace Data Cloud Bearer Token**.
4. Choose who may use the credential and click **Save**. Never put a key in a prompt or workflow export.

![Dify tool authorization dialog](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/2522b2f57210597af2db866445319334a1677a23/_assets/tutorial/02-authorize.png)

## 4. Build your first Workflow

Open **Studio → Create → Create from Blank → Workflow**, name it, and create this path by dragging from each node's right connector to the next node:

**Start → Nano Banana Generate Image → Nano Banana Retrieve Task → Output**.

Use the **+** button to add a **Tool**, select this plugin, and choose the exact action above. Rename the generation node **Nano Banana** and the query node **Retrieve completed task** so both steps are recognizable in the Output node. Leave Start inputs empty for this fixed first example. Keep **Retry on Failure** off on the generation node.

Select **Nano Banana Generate Image** and set these fields. Leave unmentioned optional fields empty.

| Dify field | First-run value |
|---|---|
| Model (`model`) | `nano-banana-2-lite` |
| Resolution (`resolution`) | `1K` |
| Aspect ratio (`aspect_ratio`) | `1:1` |
| Image count (`count`) | `1` |

**Prompt** (`prompt`):

```text
A single teal ceramic cube on a plain cream background, studio product photograph, no text.
```

For editing, select **Nano Banana Edit Image**, set **Reference image URLs** to a JSON array such as `["https://your-domain.example/input.png"]`, and describe the change. Replace the placeholder URL with your own accessible image. Model variants have separate access and pricing.

Source version 0.0.7 leaves **Aspect ratio** empty by default for editing, preserving the first reference image's ratio. A saved workflow with an explicit ratio keeps that choice. `nano-banana` and `nano-banana-2-lite`, including their `:official` variants, require `1K`; incompatible resolutions are rejected before submission. Generation continues to default to 1:1. Choose `auto` to infer a ratio from the prompt in generation or editing. Check your installed Marketplace version for availability.

## 5. Wait for the same task and map the result

Select **Nano Banana Retrieve Task**. In **Task ID**, click the variable picker (or type `/`) and choose **Nano Banana → task_id**. It must be the output variable from the generation node, not its name typed as plain text. Set **Wait up to seconds** to `240`; leave Trace ID empty for this example.

Select **Output**, click **+** to add output fields, and choose the variables below from **Retrieve completed task**:

| Output name | Select from query node | Type |
|---|---|---|
| status | status | String |
| success | success | Boolean |
| task_id | task_id | String |
| media_urls | media_urls | Array[String] |
| result | result | Object |

![Map the query outputs](https://raw.githubusercontent.com/AceDataCloud/NanoBananaDify/0a120a8eaa6165871c166655e2af2e6a9e8abf00/_assets/tutorial/05-output.png)

Click **Test Run → Start Run**. Generation may finish before the bounded wait expires; otherwise `status=pending` is normal. **Do not rerun the whole workflow while it is pending**, because that submits a new generation. Copy its task ID and create a separate **Start → Nano Banana Retrieve Task → Output** workflow with that ID and a wait of 0 or 240. Query the same ID until `status=succeeded` and `success=true`; then open the links in `media_urls`. A green Dify workflow alone is not proof that the service task finished.

## 6. Check the expected output

A completed result has this shape (the URL below illustrates the field; use your own returned URL):

```json
{
  "status": "succeeded",
  "success": true,
  "media_urls": [
    "https://.../result.png"
  ]
}
```

For generation or editing, select `nano-banana-2.1` in **Model** to use 1K, 2K or 4K. The default is `nano-banana-2-lite`. Check current pricing before switching.

## Troubleshooting

| What you see | What to do |
|---|---|
| Authorization fails / 401 or 403 | Copy the full API token, remove `Bearer `, check service access, balance, expiration and Allowed APIs. |
| Invalid parameter / 400 | Check the model, resolution and aspect ratio combination. For an edit, choose Nano Banana Edit Image and add a reference URL. |
| `pending` or an empty media list | Query the same task ID again. Never regenerate just to poll. |
| HTTP 429 | Wait, reduce concurrency and check service limits; do not enable automatic paid retries. |
| Timeout / 5xx / failed task | Inspect the original task or request history before resubmitting. Contact support with task/trace ID, never your key. |
| Media link will not load | Check the task is terminal and the returned link is accessible from the Dify server/browser. |

## Privacy, cost and support

The free plugin sends your chosen inputs and token to `api.acedata.cloud`; API calls follow current service pricing. Keys stay in Dify credential storage. See [Privacy](https://github.com/AceDataCloud/NanoBananaDify/blob/main/PRIVACY.md). Only submit content you have permission to process.

[Source](https://github.com/AceDataCloud/NanoBananaDify) · [Report a problem](https://github.com/AceDataCloud/NanoBananaDify/issues) · dev@acedata.cloud · [Advanced capabilities](https://github.com/AceDataCloud/NanoBananaDify/blob/main/CAPABILITIES.md). Development and test evidence live in the source repository, separate from this first-run guide.
