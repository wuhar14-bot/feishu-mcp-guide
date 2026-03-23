# Feishu MCP Setup Guide for Claude Code

This guide walks you through connecting Claude Code to Feishu (飞书) via the `lark-mcp` MCP server, so your Claude AI can read and write Feishu documents, operate Bitable tables, search wikis, and more.

---

## What You Can Do After Setup

| Feature | Works? |
|---|---|
| Create / read Feishu documents | ✅ |
| Create and edit Bitable tables | ✅ |
| Search wiki / cloud docs | ✅ |
| Read group message history | ✅ |
| Send messages to internal groups (bot must be in group) | ✅ |
| Send single-chat messages to enterprise users | ✅ (enterprise version only) |
| Send single-chat messages to personal Feishu users | ❌ Not supported |
| Add bot to external (cross-tenant) groups | ❌ Not supported |

> **Note**: This guide is for **personal Feishu accounts** (飞书个人版). Enterprise Feishu users have fewer restrictions and more features available.

---

## Prerequisites

- A Feishu account (personal or enterprise)
- Claude Code installed (`npm install -g @anthropic-ai/claude-code`)
- Node.js installed

---

## Step 1 — Create a Feishu App

1. Go to [https://open.feishu.cn](https://open.feishu.cn) and log in with your Feishu account
2. Click **「开发者后台」** (Developer Console) in the top right
3. Click **「创建企业自建应用」** (Create Enterprise Self-Built App)
4. Fill in:
   - **App Name**: `Claude MCP` (or any name you like)
   - **Description**: `用于 Claude Code 集成飞书功能`
5. Click **「确认创建」**

---

## Step 2 — Enable Bot Capability

1. In your app, go to **「应用能力」** → **「添加应用能力」**
2. Find **「机器人」** (Bot) and enable it
3. Click **「创建版本」** at the top to save (required after any change)

---

## Step 3 — Configure Permissions

Go to **「权限管理」** (Permission Management).

### Messaging & Groups (`消息与群组`)
Enable all permissions under both tabs:
- `im:chat` — Get and update group info
- `im:chat:read` — View group info
- `im:message` — Get and send messages
- `im:message:send_as_bot` — Send messages as bot

### Cloud Documents (`云文档`)
Enable all permissions:
- View, comment and edit documents
- Create documents
- View cloud space info
- View wiki
- Operate Bitable

### Other categories
Enable all permissions across all categories for full functionality.

> **Tip**: Click the tab **「用户身份权限 user_access_token」** and enable all permissions there too.

---

## Step 4 — Configure OAuth Redirect URL

1. Go to **「安全设置」** (Security Settings)
2. Find **「重定向URL」** (Redirect URLs)
3. Click **「添加重定向URL」** and enter:
   ```
   http://localhost:3000/callback
   ```
4. Save

> ⚠️ This step is required. Without it, OAuth login will fail.

---

## Step 5 — Publish the App

1. Go to **「版本管理与发布」**
2. Click **「创建版本」**
3. Enter a version number (e.g., `1.0.0`)
4. Fill in update notes (e.g., `Initial release`)
5. Click **「提交发布」**

> Personal Feishu apps are **exempt from review** — they go live immediately after submission.

> ⚠️ After **any** permission or config change, you must create a new version and publish again.

---

## Step 6 — Get Your App Credentials

Go to **「凭证与基础信息」** (Credentials & Basic Info) and note down:
- **App ID** (`cli_xxxxxxxxxxxxxxxx`)
- **App Secret**

---

## Step 7 — Register lark-mcp in Claude Code

Open your terminal and run:

```bash
claude mcp add-json --scope=user lark-mcp '{
  "command": "npx",
  "args": [
    "-y",
    "@larksuiteoapi/lark-mcp",
    "mcp",
    "-a", "YOUR_APP_ID",
    "-s", "YOUR_APP_SECRET",
    "--oauth"
  ]
}'
```

Replace `YOUR_APP_ID` and `YOUR_APP_SECRET` with your actual values.

> ⚠️ Must use `--scope=user`, not `--scope=project`, otherwise `/mcp` won't find it.

---

## Step 8 — Authorize via OAuth

1. Restart Claude Code
2. The first time you use a Feishu tool, a browser window will open automatically
3. Log in to your Feishu account and authorize the app
4. You'll see `success` in the browser — return to Claude Code

---

## Usage Examples

Once set up, just tell Claude what you want:

```
帮我在飞书新建一个多维表格，叫「项目跟踪」
```

```
在多维表格 [URL] 里添加一条记录：项目名「网站改版」，状态「进行中」
```

```
搜索飞书文档「季度报告」
```

```
给 [群名] 发一条消息说「会议推迟到3点」
```

---

## Known Limitations (Personal Version)

| Limitation | Reason |
|---|---|
| Cannot send bot single-chat messages to users | Bot availability restrictions in personal version |
| Cannot add bot to external (cross-tenant) groups | Feishu policy for external groups |
| Cannot list members of external groups | Same policy |

---

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `Bot ability is not activated` (232025) | Bot capability not enabled or not published | Enable bot in app capabilities, then publish |
| `Bot has NO availability to this user` (230013) | User not in bot's availability scope | Personal version limitation; use enterprise for full messaging |
| `Bot/User can NOT be out of the chat` (230002) | Bot not in the group | Add bot to the group first |
| `Access denied` (99991672) | Missing permission | Enable the required permission and republish |
| OAuth fails / no redirect | Redirect URL not configured | Add `http://localhost:3000/callback` in Security Settings |
| lark-mcp not found after setup | Wrong scope used | Use `--scope=user` not `--scope=project` |

---

## Reference

- [lark-mcp on npm](https://www.npmjs.com/package/@larksuiteoapi/lark-mcp)
- [Feishu Open Platform](https://open.feishu.cn)
- [lark-mcp GitHub](https://github.com/larksuite/lark-mcp)
