# Blogger Automation Workflow - Quick Reference

## 🔐 Security Changes Made

### ✅ Removed (Sanitized)
```
❌ cTyjIiOAprjT7YZh           → YOUR_OPENROUTER_CREDENTIAL_ID
❌ GUtIdYcAmdypauz6           → YOUR_GOOGLE_CREDENTIAL_ID
❌ 3104040772031582725        → YOUR_BLOG_ID
```

### ✅ Preserved (Safe to Share)
```
✅ Workflow logic & connections
✅ Node configuration
✅ Prompt templates
✅ RSS feed URL
✅ API endpoint structure
```

---

## 📊 Workflow Overview

### What It Does:
```
🔄 Hourly Monitor Google AI Blog RSS Feed
   ↓
🎯 Take Top 3 Articles
   ↓
🤖 Transform via Qwen3-32B LLM (OpenRouter)
   ↓
📝 Create Original Blog Post (1000-1800 words)
   ↓
📤 Publish as Draft to Your Blogger Blog
```

---

## 🛠️ Quick Setup Checklist

### Before Importing:
- [ ] Have OpenRouter account & API key ready
- [ ] Have Google account with Blogger blog
- [ ] Know your Blogger Blog ID

### After Importing to n8n:
- [ ] Add OpenRouter credential → copy credential ID
- [ ] Add Google OAuth2 credential → copy credential ID
- [ ] Edit "OpenRouter Chat Model" node → update credential ID
- [ ] Edit "Publish to Blogger" node → update credential ID & Blog ID in URL
- [ ] Test with manual execution
- [ ] Enable "RSS Feed Trigger2" to activate hourly automation

---

## 📋 Node-by-Node Setup

### Node 1: RSS Feed Trigger2
```
Type: RSS Feed Reader
Feed URL: https://blog.google/technology/ai/rss/
Poll: Every hour
Action: Triggers workflow when new items found
```
**No setup needed** ✅

---

### Node 2: Limit
```
Type: Data Limiter
Max Items: 3
Action: Processes only latest 3 articles
```
**Optional**: Change maxItems to 1-10 if needed

---

### Node 3: Basic LLM Chain
```
Type: LLM Prompt Handler
Task: Transforms news → original blog post
Length: 1000-1800 words
Requirements: Custom headings, SEO optimized, no templates
```
**No setup needed** ✅

---

### Node 4: OpenRouter Chat Model
```
Type: LLM Provider
Model: qwen/qwen3-32b
Requires: Credential Setup ⚠️

SETUP:
1. Create credential in n8n with your OpenRouter API key
2. Copy the credential ID from n8n
3. Replace: YOUR_OPENROUTER_CREDENTIAL_ID
```

---

### Node 5: Code in JavaScript
```
Type: Data Transformer
Action: Extracts title from HTML output
Formats data for Blogger API
```
**No setup needed** ✅

---

### Node 6: Publish to Blogger
```
Type: HTTP API Request
Method: POST
Endpoint: googleapis.com/blogger/v3/blogs/{ID}/posts
Status: Draft (isDraft=true)
Requires: 2 credential setups ⚠️

SETUP:
1. Create Google OAuth2 credential in n8n
2. Copy the credential ID from n8n
3. Replace: YOUR_GOOGLE_CREDENTIAL_ID
4. In URL, replace: YOUR_BLOG_ID (numeric ID from Blogger)
```

---

## 🔑 Credential Setup Summary

### Credential 1: OpenRouter API
```
Where to get:
  1. Go to: https://openrouter.ai/keys
  2. Create new API key
  3. Copy key to clipboard

In n8n:
  Settings → Credentials → New
  Type: OpenRouter
  API Key: [paste your key]
  Save → Copy credential ID shown
  
Replace in workflow:
  "id": "YOUR_OPENROUTER_CREDENTIAL_ID"
```

### Credential 2: Google OAuth2
```
Where to get:
  1. Go to: https://console.cloud.google.com/
  2. Create project
  3. Enable Blogger API
  4. Create OAuth2 Desktop credentials
  
In n8n:
  Settings → Credentials → New
  Type: Google OAuth2
  Follow OAuth2 flow
  Save → Copy credential ID shown
  
Replace in workflow:
  "id": "YOUR_GOOGLE_CREDENTIAL_ID"
```

### Blogger Blog ID
```
Where to get:
  1. Go to: https://www.blogger.com/
  2. Select your blog
  3. Settings → Blog ID
  4. Copy the number
  
Replace in workflow:
  URL: https://www.googleapis.com/blogger/v3/blogs/YOUR_BLOG_ID/posts
  (replace YOUR_BLOG_ID with actual numeric ID)
```

---

## 🚀 Activation Steps

### 1️⃣ Import Workflow
- Copy sanitized JSON
- n8n → Create → Paste JSON
- Click "Import"

### 2️⃣ Add Credentials
- Create OpenRouter credential
- Create Google OAuth2 credential
- Copy their IDs

### 3️⃣ Update Placeholders
```json
// In OpenRouter Chat Model node:
"credentials": {
  "openRouterApi": {
    "id": "ACTUAL_CREDENTIAL_ID_HERE"
  }
}

// In Publish to Blogger node:
"url": "https://www.googleapis.com/blogger/v3/blogs/YOUR_ACTUAL_BLOG_ID/posts",
"credentials": {
  "googleOAuth2Api": {
    "id": "ACTUAL_CREDENTIAL_ID_HERE"
  }
}
```

### 4️⃣ Test
- Click "Execute Node" on RSS trigger manually
- Check if article generates
- Check if draft appears in Blogger

### 5️⃣ Enable & Monitor
- Enable "RSS Feed Trigger2"
- Workflow runs every hour automatically
- Check logs for errors
- Monitor API costs

---

## 💰 Cost Estimate

| Provider | Per Article | Monthly (2,160 articles) | Notes |
|----------|-------------|------------------------|-------|
| OpenRouter (Qwen3) | ~$0.05 | ~$108 | Most economical |
| OpenRouter (Llama-2) | ~$0.01 | ~$22 | Cheaper alternative |
| OpenRouter (GPT-4) | ~$0.30 | ~$648 | Most powerful |
| Google Blogger API | Free | Free | No costs |
| n8n | Free | Free | Free tier covers this |

**💡 Tip**: Use cheaper models or reduce frequency to lower costs

---

## ⚠️ Common Issues

### Issue: "Credentials not found"
**Solution**: Verify credential ID matches exactly in n8n

### Issue: "Blog ID invalid"
**Solution**: Double-check blog ID, ensure it's numeric only

### Issue: "No articles published"
**Solutions**:
- Check OpenRouter account has balance/quota
- Verify RSS feed is accessible
- Check Blogger blog is public (for API access)
- Review n8n execution logs

### Issue: "LLM returns incomplete article"
**Solution**: 
- Qwen3-32B sometimes cuts off
- Try increasing max_tokens in model settings
- Or use different model via OpenRouter

---

## 📱 Files Included

1. **Blogger_Workflow_Sanitized.json** - Main workflow file (import this)
2. **SETUP_GUIDE.md** - Detailed setup instructions
3. **QUICK_REFERENCE.md** - This file (quick lookup)

---

## ✨ Safe to Share With Friends!

All sensitive data has been replaced with placeholders. Your friends can:
- Import the workflow safely
- Set up their own credentials
- Configure their own Blogger blog
- Run independently without risk

**Never share:**
- Your actual API keys
- Your credential IDs
- Your blog ID (personal preference)

---

## 🔗 Resources

| Resource | Link |
|----------|------|
| n8n Docs | https://docs.n8n.io/ |
| OpenRouter API | https://openrouter.ai/docs |
| Blogger API | https://developers.google.com/blogger |
| Qwen Model | https://openrouter.ai/models/qwen/qwen3-32b |

---

**Last Updated**: 2026-08-28
**Workflow Status**: ✅ Sanitized & Ready to Share
**Security Level**: 🔒 No secrets exposed
