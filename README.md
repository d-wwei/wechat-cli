# wechat-cli

Zero-dependency CLI for publishing articles to WeChat Official Accounts. Pure shell + curl, no Python/Node/Go runtime needed.

## Why

WeChat Official Account publishing requires uploading images to their CDN, creating drafts via API, and submitting for publish. Existing tools are either full MCP servers (15+ tool definitions eating context tokens) or web apps. This is a single shell script that does the job.

Built for integration with AI writing pipelines (Claude Code, Codex, etc.) where context window efficiency matters.

## Install

```bash
# Download and make executable
curl -fsSL https://raw.githubusercontent.com/d-wwei/wechat-cli/main/wechat-cli -o ~/.local/bin/wechat-cli
chmod +x ~/.local/bin/wechat-cli

# Create config
wechat-cli init
# Edit ~/.config/wechat-cli/config with your AppID and AppSecret
```

Or clone the repo:

```bash
git clone https://github.com/d-wwei/wechat-cli.git
ln -s "$(pwd)/wechat-cli/wechat-cli" ~/.local/bin/wechat-cli
```

## Requirements

- `curl` (macOS/Linux built-in)
- A verified WeChat Official Account with API access (AppID + AppSecret)
- Server IP whitelisted in WeChat admin console

> **Note**: Starting July 2025, personal and unverified accounts lose API access. Only verified service/subscription accounts retain full API capabilities.

## Usage

```bash
# 1. Initialize config
wechat-cli init
# Edit ~/.config/wechat-cli/config:
#   WECHAT_APPID="your_app_id"
#   WECHAT_SECRET="your_app_secret"

# 2. Test authentication
wechat-cli token

# 3. Publish an article
wechat-cli upload-images article.html                    # local images → WeChat CDN
wechat-cli upload-thumb cover.png                        # cover image → media_id
wechat-cli draft --title "Article Title" --html article.html --thumb THUMB_MEDIA_ID
wechat-cli publish DRAFT_MEDIA_ID
wechat-cli status PUBLISH_ID                             # check publish status
```

## Commands

| Command | Description | Output |
|---|---|---|
| `init` | Create config file | `~/.config/wechat-cli/config` |
| `token` | Get / refresh access token | token string |
| `upload-img <file>` | Upload article image | WeChat CDN URL |
| `upload-thumb <file>` | Upload cover image as permanent material | media_id |
| `upload-images <html>` | Batch-upload local images in HTML, replace URLs in-place | modified HTML file |
| `draft --title T --html F [--thumb ID] [--author A] [--digest D]` | Create article draft | media_id |
| `publish <media_id>` | Submit draft for publishing | publish_id |
| `status <publish_id>` | Check publish status | JSON response |

## Key Features

**`upload-images`** is the most useful command. It scans an HTML file for local image references (`src="images/xxx.png"`), uploads each to WeChat's CDN, and replaces the URLs in-place. This automates the most tedious part of WeChat publishing.

**Token caching**: Access tokens are cached locally with a 2-hour TTL (5-minute early refresh buffer). No redundant API calls.

**JSON handling**: Pure awk/sed — no jq or python dependency. Large HTML files are streamed via temp files to avoid `ARG_MAX` limits.

**Security**: Config file is `chmod 600`. Credentials stay local.

## Integration with AI Writing Pipelines

This tool is designed to be called from shell-based AI workflows:

```bash
# In a Claude Code skill or agent pipeline:
wechat-cli upload-images "$HTML_FILE"
MEDIA_ID=$(wechat-cli draft --title "$TITLE" --html "$HTML_FILE" --thumb "$THUMB_ID")
wechat-cli publish "$MEDIA_ID"
```

Compared to using a full MCP server (15 tool definitions permanently in context), a CLI call via Bash uses zero context tokens until invoked, and only the command + output appear in the conversation.

## WeChat API Coverage

This tool wraps 5 WeChat Official Account APIs:

| API Endpoint | CLI Command |
|---|---|
| `POST /cgi-bin/token` | `token` |
| `POST /cgi-bin/media/uploadimg` | `upload-img` |
| `POST /cgi-bin/material/add_material` | `upload-thumb` |
| `POST /cgi-bin/draft/add` | `draft` |
| `POST /cgi-bin/freepublish/submit` | `publish` |
| `POST /cgi-bin/freepublish/get` | `status` |

## License

MIT
