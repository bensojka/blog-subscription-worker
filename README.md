# Blog Subscription Worker

A Cloudflare Worker that manages RSS blog subscriptions and sends email digests via Marketo integration.

**⚠️ Important Recovery Notice:** This project was recovered from Cloudflare Workers after losing access to the original Git repository. The original Worker source code could not be downloaded from Cloudflare (they don't provide this functionality). This repository contains:

- ✅ HTML dashboard interface (downloaded from live deployment)
- ✅ wrangler.toml configuration (with bindings, vars, secrets info)
- ✅ Placeholder Worker script (serves HTML but lacks backend functionality)
- ❌ Original backend logic (RSS polling, Marketo integration, email sending) - needs to be rebuilt

## Live Deployment

https://blog-subscription-worker.bms9206.workers.dev/

## Features (Original)

Based on the recovered HTML dashboard and Worker metadata, the original Worker included:

- **RSS Feed Polling**: Monitors RSS feeds for new blog posts
- **Marketo Integration**: Sends emails via Marketo API
- **Digest Emails**: Scheduled daily digest of new posts
- **Instant Emails**: Immediate notification for new posts
- **Activity Logging**: Tracks polling and digest activity
- **KV Storage**: Uses Cloudflare KV for state management
- **Dashboard UI**: Web interface for managing feed subscriptions

## Worker Configuration

### Bindings
- **KV Namespace**: `BLOG_STATE` (ID: 87464cf47f414fcea1c208eb5297ab3d)

### Environment Variables
- `MAX_DIGEST_POSTS`: "10"
- `RSS_FEED_URL`: RSS feed URL
- `SEND_DIGEST_EMAILS`: "true"
- `SEND_INSTANT_EMAILS`: "true"
- `DIGEST_CRON`: "0 13 * * *" (daily at 1 PM UTC)

### Secrets (Marketo Integration)
- `MARKETO_BASE_URL`
- `MARKETO_CLIENT_ID`
- `MARKETO_CLIENT_SECRET`
- `MARKETO_DESTINATION_FOLDER_ID`
- `MARKETO_DIGEST_PROGRAM_ID`
- `MARKETO_INSTANT_PROGRAM_ID`
- `MARKETO_SUBSCRIBER_LIST_ID`

### Scheduled Tasks
- Cron: `0 13 * * *` (daily digest)

## Development

### Prerequisites
- Node.js
- npm
- Wrangler CLI
- Cloudflare account with Workers and KV enabled

### Installation
```bash
npm install
```

### Local Development
```bash
npm run dev
```

### Deployment
```bash
npm run deploy
```

### View Logs
```bash
npm run tail
```

## Recovery Notes

### What Was Recovered
- HTML dashboard interface from live deployment
- Worker metadata (handlers, bindings, environment variables)
- wrangler.toml configuration

### What Needs to Be Rebuilt
The following backend functionality needs to be implemented from scratch:

1. **RSS Feed Polling Logic**
   - Fetch RSS feeds at scheduled intervals
   - Parse XML/Atom feeds
   - Track seen posts in KV storage

2. **Marketo Integration**
   - Authenticate with Marketo API
   - Send emails via Marketo
   - Handle program and list management

3. **Email Sending**
   - Digest email compilation
   - Instant email triggers
   - Email template rendering

4. **API Endpoints**
   - `/api/feed/*` - Feed management
   - `/api/feed/*/status` - Feed status
   - `/api/feed/*/log` - Activity log
   - `/api/marketo/folder-lookup` - Marketo folder lookup

5. **Scheduled Tasks**
   - Daily digest cron job
   - RSS polling logic

### Rebuilding the Worker

Use the HTML dashboard (`public/index.html`) as a reference for the expected API endpoints and functionality. The dashboard JavaScript contains the expected API calls and response formats.

## Project Structure

```
blog-subscription-worker/
├── public/
│   └── index.html          # Dashboard interface (recovered)
├── src/
│   └── index.js            # Worker script (placeholder - needs implementation)
├── wrangler.toml           # Cloudflare Workers configuration
├── package.json            # Node.js dependencies
└── README.md              # This file
```

## License

MIT
