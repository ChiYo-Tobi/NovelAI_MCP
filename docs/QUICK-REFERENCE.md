# 工具和图片速查

接入地址是 `https://api.chiyotobi.party/mcp/mcp`，传输方式为无状态 Streamable HTTP。**每次请求独立鉴权**：省略 `Authorization` 是匿名模式；`Authorization: Bearer USER_API_KEY` 是个人模式。头格式错误返回 401，把服务端保留密钥作为个人密钥发送返回 403。切换模式后重新调用 `tools/list` 看当前可用工具及参数，不用重新握手。

初始化后，带协商的 `MCP-Protocol-Version` 用 POST 发送 `notifications/initialized`（202），后续工具请求也在各自的 POST 上收取响应。服务不下发也不要求 `Mcp-Session-Id`，旧 ID 会被忽略，不能继承权限。闲置期间不必保活；协议端点不提供独立 SSE 流或会话终止操作（GET、DELETE 返回 405）。这不影响用 GET 下载有效期内的图片。

| 工具 | 匿名 | 个人 | 输入 / 返回 |
|---|:---:|:---:|---|
| `get_nai_prompt` | ✓ | ✓ | 无参数 `{}`，返回完整提示词模板；首次生图或重绘前先调用 |
| `generate_image` | ✓ | ✓ | 传 `base_prompt` 文生图，匿名默认 V5 Medium，个人默认 V5 Full，`n_samples` 固定为 1 |
| `img2img` | — | ✓ | 用 `source_image`、`base_prompt` 重绘；`strength` 调整改动幅度 |
| `inpaint_image` | — | ✓ | 源图、提示词加 `mask_image` 或 `mask_regions`；不要传 Vibe 参考 |
| `augment_image` | — | ✓ | `source_image` 加 `req_type`，如线稿、着色或去背景 |
| `upscale_image` | — | ✓ | 放大源图；默认先将过大输入等比缩到 1,048,576 像素以内 |
| `encode_vibe` | — | ✓ | 为 V4.5 编码风格参考，返回可在相同模型中复用的 `vibe_id`；它不是图片 ID |
| `suggest_tags` | — | ✓ | 根据 `prompt` 片段建议标签；支持 `en`、`jp` |
| `get_subscription` | — | ✓ | 查询上游 `/v1/usage`，返回当前个人密钥的余额/用量中文摘要及完整原始 JSON。计费单位和扣费规则以上游为准 |

## 第一次调用

1. 调用 `get_nai_prompt`，参数 `{}`。模板是随服务交付的完整 [`prompts/novelAI_prompt.md`](../prompts/novelAI_prompt.md)，不是另一个服务或网页。
2. 按模板组织 `base_prompt`。下面仅演示 `generate_image` 的参数形状，两种模式都可用：

   ```json
   {
     "base_prompt": "coastal lighthouse, ocean, dawn, watercolor",
     "model": "nai-diffusion-5-full-medium",
     "width": 1024,
     "height": 1024,
     "steps": 14,
     "n_samples": 1
   }
   ```

3. 将返回的原图和标注的下载链接展示给用户。需要长期保存时下载原图；默认 300 秒后链接和 ID 不再可读。若原图已返回但保存短链失败，不要自动重试生成，以免重复扣费。

## 模型和免费额度

- 免费档的 V5 仅提供 `nai-diffusion-5-full-medium`。付费档还可选 `nai-diffusion-5-full`（默认）和 `nai-diffusion-5-curated`。V5 支持透明背景，不支持 Vibe 或精确参考。
- Medium 固定 14 步、`k_euler_ancestral` 和 `cfg_rescale=0`，保留 `scale`。个人模式用 Medium 调用 `inpaint_image` 时，服务自动切换到 `nai-diffusion-5-full-medium-inpainting`。
- V4.5：`nai-diffusion-4-5-full`、`nai-diffusion-4-5-curated`。付费请求可选择精确参考或 Vibe 参考，不能混用。使用参考时建议显式指定模型。
- 匿名仅限纯文生图。一张图的宽、高均须是 64 的正整数倍，总像素不超过 1,048,576，步数不超过 28。不要传参考字段，空数组也不行。
- 所有匿名用户共享过去 5 小时的额度，V4.5 合计 400 张，V5 Medium 合计 70 张。并发调用先预占，失败会退回，保留数据卷重启时用量不重置。
- 免费额度用完或上游限流时，MCP 工具返回 `isError: true` 和 `_meta.statusCode: 429`。有恢复时间时，正文显示北京时间，`_meta.retryAt` 为 UTC 时间。请等到提示的时间再试，或配置个人密钥。

## 图片输入和下载

付费工具的 `source_image` 等图像参数接受有效期内的 **43 位 `image_id`**、本站原始短链、公网 HTTPS 图片直链、Base64 或 `data:image/...;base64,...`。不能传服务器文件路径、`file:` URL 或私网下载地址。用图像 ID 做下一步处理不必把大图上传第二次。

公网图片路径为 `/mcp/novelai-images/{image_id}.{ext}`（`ext` 为 `png`、`webp` 或 `jpg`，应使用回执里的实际扩展名）。归档到期后，知道 ID 或还有链接都不能重新读取；保留命名卷不会延长 TTL。服务端的额度和 Vibe 缓存与这些短期图片分卷保存。

[五种客户端的完整配置](../README.md) · [运行、反代与回滚](QUICKSTART-HTTP.md)
