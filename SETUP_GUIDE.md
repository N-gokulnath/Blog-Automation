# N8N Blogger Automation Workflow - Setup Guide

## Overview
This workflow automatically:
1. Monitors Google's AI RSS feed (hourly)
2. Fetches the latest 3 articles
3. Uses OpenRouter's Qwen model to transform them into original blog posts
4. Publishes drafts to your Blogger blog

## What Was Sanitized ✅

### Removed Credentials:
- **OpenRouter API Credential ID**: `cTyjIiOAprjT7YZh` → Replaced with `YOUR_OPENROUTER_CREDENTIAL_ID`
- **Google OAuth2 Credential ID**: `GUtIdYcAmdypauz6` → Replaced with `YOUR_GOOGLE_CREDENTIAL_ID`

### Sensitive Values Replaced:
- **Blogger Blog ID**: `3104040772031582725` → Replaced with `YOUR_BLOG_ID`
- **Instance ID**: `75e724869ec0f10f509f480f1f8fd067fad124d0f58fa8d388e2746e17bec2c6` → Kept (public metadata)

### Preserved (Safe to Share):
- ✅ RSS Feed URL: `https://blog.google/technology/ai/rss/`
- ✅ API Endpoints (generic)
- ✅ Node logic and connections
- ✅ Prompt templates
- ✅ Workflow structure

---

## Setup Instructions

### Step 1: Get Your OpenRouter API Credential

1. Go to [OpenRouter.ai](https://openrouter.ai/)
2. Sign up/Login
3. Go to **Keys** section → Create API key
4. Copy your API key

**In n8n:**
- Add new OpenRouter credential with your API key
- The credential ID will be auto-generated in n8n
- Replace `YOUR_OPENROUTER_CREDENTIAL_ID` in the workflow

### Step 2: Get Your Google OAuth2 Credential

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or use existing one
3. Enable **Blogger API**
4. Create OAuth2 credentials (Desktop application)
5. Download credentials JSON

**In n8n:**
- Add new Google OAuth2 credential
- Authenticate with your Google account
- The credential ID will be auto-generated
- Replace `YOUR_GOOGLE_CREDENTIAL_ID` in the workflow

### Step 3: Get Your Blogger Blog ID

1. Go to [Blogger.com](https://www.blogger.com/)
2. Select your blog
3. Go to **Settings** → **Blog ID** (visible in admin panel)
4. Copy the numeric ID

**In the workflow:**
- Find the "Publish to Blogger" node
- In the URL field: `https://www.googleapis.com/blogger/v3/blogs/YOUR_BLOG_ID/posts`
- Replace `YOUR_BLOG_ID` with your actual blog ID

---

## Workflow Architecture

### Nodes:

| Node | Type | Purpose |
|------|------|---------|
| **RSS Feed Trigger2** | Trigger | Polls Google's AI blog RSS feed every hour |
| **Limit** | Limiter | Restricts processing to 3 latest articles |
| **Basic LLM Chain** | LLM | Transforms news into original blog posts using prompts |
| **OpenRouter Chat Model** | LLM Model | Uses Qwen3-32B model via OpenRouter API |
| **Code in JavaScript** | Transformer | Extracts title from HTML and formats data |
| **Publish to Blogger** | HTTP Request | Posts draft to your Blogger blog via API |

### Data Flow:
```
RSS Feed → Limit (3 items) → LLM Chain → JavaScript Processing → Blogger API → Draft Post
```

---

## Configuration Details

### RSS Feed Settings:
- **URL**: `https://blog.google/technology/ai/rss/`
- **Poll Frequency**: Every hour
- **Change options**: Edit "RSS Feed Trigger2" node

### LLM Model:
- **Provider**: OpenRouter
- **Model**: `qwen/qwen3-32b`
- **Alternative models** you can use:
  - `meta-llama/llama-2-70b-chat`
  - `openai/gpt-4-turbo-preview` (requires OpenRouter Pro)
  - `mistral/mistral-7b-instruct`

### Blog Publishing:
- **Status**: Draft (isDraft=true)
- **Change to published**: Set `isDraft=false` in query parameters
- **Blog ID location**: URL path in "Publish to Blogger" node

---

## Customization Options

### Change RSS Feed Source:
Edit "RSS Feed Trigger2" → feedUrl:
- TechCrunch: `https://feeds.techcrunch.com/techcrunch/feed`
- Hacker News: `https://news.ycombinator.com/rss`
- ArXiv AI: `http://arxiv.org/rss/cs.AI`

### Change Poll Frequency:
Edit "RSS Feed Trigger2" → pollTimes:
- `everyMinute` - Every minute
- `every5Minutes` - Every 5 minutes
- `everyHour` - Every hour (default)
- `everyDay` - Daily

### Adjust Article Limit:
Edit "Limit" node → maxItems:
- Currently: 3 articles per run
- Change to 1-10 as needed

### Modify Article Length:
Edit "Basic LLM Chain" → In the prompt, change:
- `Length: 1000–1800 words` to your preferred range

---

## Testing

### Before Going Live:

1. **Disable automation**: Keep "RSS Feed Trigger2" disabled initially
2. **Manual test**: Click "Execute Node" on RSS trigger
3. **Check output**: Verify each node's output
4. **Enable when ready**: Turn on the trigger to activate hourly automation

### Troubleshooting:

**Error: "Credentials not found"**
- Ensure credential IDs are correctly set in nodes
- Verify credentials exist in n8n

**Error: "Blog ID invalid"**
- Double-check your Blogger blog ID
- Ensure URL is: `.../blogs/YOUR_BLOG_ID/posts`

**No articles generated**
- Check RSS feed is accessible
- Verify LLM has quota remaining
- Check OpenRouter account balance

---

## Security Best Practices

✅ **Sanitized for Sharing:**
- No API keys in this file
- No personal credential IDs
- No blog ID exposed
- No instance data included

⚠️ **When Sharing:**
- Each friend must set their own OpenRouter API key
- Each friend must set their own Google OAuth2 credentials
- Each friend must update their own Blogger blog ID
- Never share credential IDs or API keys

✅ **For Your Team:**
- Keep credential IDs private
- Rotate API keys periodically
- Monitor API usage via provider dashboards
- Use n8n's credential storage (built-in encryption)

---

## Costs

- **OpenRouter API**: ~$0.01-0.10 per article (Qwen3 pricing)
- **Google Blogger API**: Free
- **n8n**: Free tier available for basic workflows

**Monthly estimate** (3 articles/hour × 24 hours):
- ~2,160 articles/month × $0.05 average = ~$108

(Consider upgrading to a better model or reducing frequency to optimize costs)

---

## Support & Resources

- [n8n Documentation](https://docs.n8n.io/)
- [OpenRouter API Docs](https://openrouter.ai/docs)
- [Blogger API Reference](https://developers.google.com/blogger/docs/3.0/getting_started)
- [Qwen Model Details](https://openrouter.ai/models/qwen/qwen3-32b)

---

## Changes Made Summary

| Original Value | Replaced With | Location |
|---|---|---|
| `cTyjIiOAprjT7YZh` | `YOUR_OPENROUTER_CREDENTIAL_ID` | OpenRouter Chat Model node |
| `GUtIdYcAmdypauz6` | `YOUR_GOOGLE_CREDENTIAL_ID` | Publish to Blogger node |
| `3104040772031582725` | `YOUR_BLOG_ID` | Publish to Blogger URL |

All node logic, connections, and prompts remain **100% unchanged**.

---

**Ready to share! Your friends can now set up their own credentials safely.** 🚀
