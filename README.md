# 萧容鱼 · 简易聊天网站（接 AstrBot）

```
chat.html   ← 前端（单文件，无任何外部依赖，离线可用）
bridge.py   ← 网关（纯 Python 标准库，不用 pip 装东西）
config.json ← 配置（可选，也可以全用环境变量）
```

## 一、跑起来（30 秒）

```bash
cd chat-site
python bridge.py
# 浏览器打开 http://localhost:8300
```

默认是 **demo 模式**（假回复），先把界面跑通，上传/语音/视频/图片渲染都能先试。

## 二、接上真正的 AstrBot

在 `chat-site/` 下建 `config.json`（或者用环境变量）：

```json
{
  "PORT": 8300,
  "ASTRBOT_MODE": "openai",
  "ASTRBOT_BASE": "http://127.0.0.1:6185",
  "ASTRBOT_API_KEY": "你的key",
  "ASTRBOT_MODEL": "astrbot",
  "ASTRBOT_TOKEN": "",
  "PUBLIC_BASE": ""
}
```

### 模式 A：`openai`（推荐）
AstrBot 侧装了「OpenAI 兼容接口」类插件（对外暴露 `/v1/chat/completions`）时用。
- `ASTRBOT_BASE` 填那个接口的根地址（带不带 `/v1` 都行，脚本会自动补）
- `ASTRBOT_API_KEY` 填插件里配的 key
- 可加 `SYSTEM_PROMPT` 追加系统提示词
- 网关会在内存里按 `session_id` 维护最近 40 条上下文

### 模式 B：`webchat`
对接 AstrBot 内置 WebChat 的 `/api/chat/send`。
- `ASTRBOT_BASE` 填 AstrBot 面板地址，如 `http://127.0.0.1:6185`
- `ASTRBOT_API_KEY` 填面板登录令牌
- 不同 AstrBot 版本字段可能不一样，`_webchat()` 里 payload 和解析各改两行即可

### 访问口令（可选）
不想让人随便用你的网关，就设 `ASTRBOT_TOKEN`，然后在网页右上角 ⚙️ 设置里填同一个值。
（`ASTRBOT_TOKEN` 是"网关的口令"，`ASTRBOT_API_KEY` 是"网关去对接 AstrBot 的凭证"，别搞混）

## 三、功能

- 文字聊天，SSE 流式打字机输出，可中途「停止」
- 🖼️ 图片（多选 / 粘贴 / 拖拽 / 手机拍照），气泡内懒加载预览
- 🎬 视频：选择文件，气泡内嵌 `<video>` 直接播
- 🎤 语音：浏览器直接录音（MediaRecorder），录完变成附件发送
- 📎 任意文件：上传后卡片展示，点击下载；单文件上限 200MB
- 上传进度条、失败重试提示、拖拽遮罩、粘贴上传、
- 会话 ID 可换（换 ID = 开新对话）、记录存 localStorage、深浅色主题
- 响应式，手机浏览器也能用

## 四、几点注意

1. **录音要求 https 或 localhost**：浏览器只在安全上下文给麦克风权限。
   手机上想用录音，得给网关套一层 https（反代 / 隧道）。
2. `bridge.py` 监听 `0.0.0.0:8300`，同局域网手机可以用 `http://电脑IP:8300` 访问（录音除外）。
3. 上传的文件存在 `chat-site/uploads/`，不自动清理，定期删。
4. 无第三方依赖，Python 3.8+ 即可；`chat.html` 也可以丢任何静态服务器上，网关地址在 ⚙️ 里改。
