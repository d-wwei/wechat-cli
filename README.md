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

# 3. Check & publish an article
wechat-cli check article.html                             # pre-publish readiness check
wechat-cli upload-images article.html                     # local images → WeChat CDN
wechat-cli upload-thumb cover.png                         # cover image → media_id
wechat-cli draft --title "Article Title" --html article.html --thumb THUMB_MEDIA_ID
wechat-cli publish DRAFT_MEDIA_ID
wechat-cli status PUBLISH_ID                              # check publish status
```

## Commands

| Command | Description | Output |
|---|---|---|
| `init` | Create config file | `~/.config/wechat-cli/config` |
| `token` | Get / refresh access token | token string |
| `upload-img <file>` | Upload article image | WeChat CDN URL |
| `upload-thumb <file>` | Upload cover image as permanent material | media_id |
| `upload-images <html>` | Batch-upload local images in HTML, replace URLs in-place | modified HTML file |
| `check <html>` | Pre-publish readiness check (images, links, tags, colors) | PASS / FAIL with details |
| `draft --title T --html F [--thumb ID] [--author A] [--digest D]` | Create article draft | media_id |
| `draft --from-json <file>` | Create draft from pre-built JSON file | media_id |
| `publish <media_id>` | Submit draft for publishing | publish_id |
| `status <publish_id>` | Check publish status | JSON response |

## Key Features

**`check`** validates HTML before publishing. Catches common WeChat pitfalls:
- Local images not yet uploaded to WeChat CDN
- External links (WeChat blocks non-weixin URLs)
- `<style>` / `<script>` / `<pre>` tags (WeChat strips or breaks them)
- Pure black `#000000` colors (WeChat may hide them)

```
$ wechat-cli check article.html
FAIL:  2 local image(s) not uploaded to WeChat CDN
         images/cover.png
         images/diagram.png
         Run: wechat-cli upload-images article.html
WARN:  <style> tag found — WeChat will strip it, use inline styles
WARN:  #000000 / rgb(0,0,0) found — WeChat may hide it, use #3f3f3f
FAIL:  1 error(s), 2 warning(s) — fix errors before publishing
```

**`upload-images`** scans an HTML file for local image references (`src="images/xxx.png"`), uploads each to WeChat's CDN, and replaces the URLs in-place.

**`draft --from-json`** accepts a pre-built draft JSON file, useful for debugging or replaying drafts without re-encoding HTML.

**Error translation**: WeChat API error codes are translated to actionable messages in Chinese (e.g., `45009` → "素材数量超限，请先删除旧素材", `61023` → "IP 不在白名单").

**Token caching**: Access tokens are cached locally with a 2-hour TTL (5-minute early refresh buffer). No redundant API calls.

**JSON handling**: Pure awk/sed — no jq or python dependency. Large HTML files are streamed via temp files to avoid `ARG_MAX` limits.

**Security**: Config file is `chmod 600`. Credentials stay local.

## Integration with AI Writing Pipelines

This tool is designed to be called from shell-based AI workflows:

```bash
# In a Claude Code skill or agent pipeline:
wechat-cli check "$HTML_FILE"
wechat-cli upload-images "$HTML_FILE"
MEDIA_ID=$(wechat-cli draft --title "$TITLE" --html "$HTML_FILE" --thumb "$THUMB_ID")
wechat-cli publish "$MEDIA_ID"
```

Compared to using a full MCP server (15 tool definitions permanently in context), a CLI call via Bash uses zero context tokens until invoked, and only the command + output appear in the conversation.

## WeChat API Coverage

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
