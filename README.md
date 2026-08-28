# 🤖 AI Blog Auto-Publisher for Blogger

This is an **n8n automation workflow** that automatically:

1. Reads Google's AI news RSS feed every hour
2. Picks up to 3 new articles
3. Uses an AI model (via OpenRouter) to write a completely original, SEO-friendly blog post based on each article
4. Publishes each post as a **draft** to your Blogger blog

You don't need to write any code to use this — you just need to connect a few accounts. Follow the steps below in order.

---

## 🧩 What You Need Before You Start

- An **n8n** account or self-hosted instance (where this workflow will run)
- A **Blogger** blog (the one you want posts published to)
- A **Google Cloud** account (free) to allow the workflow to talk to Blogger
- An **OpenRouter** account (free to sign up, pay-as-you-go for AI usage) to generate the articles

---

## Step 1: Import the Workflow into n8n

1. Open your n8n instance.
2. Click **"Add Workflow"** → **"Import from File"**.
3. Select the workflow JSON file.
4. You'll now see 5 connected boxes ("nodes"): `RSS Feed Trigger2` → `Limit` → `Basic LLM Chain` (with `OpenRouter Chat Model`) → `Code in JavaScript` → `Publish to Blogger`.

---

## Step 2: Set Up Your Blogger (Google) Connection

The workflow publishes posts using Google's official Blogger API, so it needs permission to access your blog.

### 2a. Enable the Blogger API in Google Cloud

1. Go to [console.cloud.google.com](https://console.cloud.google.com/).
2. Create a new project (or use an existing one).
3. In the search bar, type **"Blogger API v3"** and open it.
4. Click **Enable**.

### 2b. Create OAuth Credentials

1. In Google Cloud Console, go to **APIs & Services → Credentials**.
2. Click **Create Credentials → OAuth client ID**.
3. If prompted, configure the **OAuth consent screen** first (choose "External" if this is a personal project, fill in the required fields, and add your own email as a test user).
4. For the OAuth client type, choose **Web application**.
5. Under **Authorized redirect URIs**, add the redirect URI shown by n8n (see next step — n8n will display this for you).
6. Click **Create**. Copy the **Client ID** and **Client Secret**.

### 2c. Connect Google Account Inside n8n

1. In your n8n workflow, click on the **"Publish to Blogger"** node.
2. Under **Credential to connect with**, click **Create New Credential**.
3. Paste in your **Client ID** and **Client Secret** from step 2b.
4. Click **Connect my account** and sign in with the Google account that owns your Blogger blog.
5. Save the credential.

### 2d. Add Your Blog ID

Every Blogger blog has a unique ID. To find yours:

1. Go to your Blogger dashboard.
2. Click **Settings**.
3. Scroll down — your **Blog ID** is shown in the URL or under "Blog ID" in settings (it's a long number).

Then in n8n:

1. Open the **"Publish to Blogger"** node.
2. Find the **URL** field, which looks like:
   ```
   https://www.googleapis.com/blogger/v3/blogs/YOUR_BLOG_ID/posts
   ```
3. Replace `YOUR_BLOG_ID` with your actual Blog ID.

---

## Step 3: Set Up the AI Writer (OpenRouter)

This workflow uses **OpenRouter** to access the AI model that writes your articles.

1. Go to [openrouter.ai](https://openrouter.ai/) and create a free account.
2. Add some credit to your account (AI usage is billed per request, usually just cents per article).
3. Go to **Keys** in your OpenRouter dashboard and create a new API key. Copy it.

Now connect it in n8n:

1. Click on the **"OpenRouter Chat Model"** node.
2. Under **Credential**, click **Create New Credential**.
3. Paste in your OpenRouter API key.
4. Save.

By default, this workflow uses the model `qwen/qwen3-32b`. You can change this to any model available on OpenRouter (e.g. a more powerful or cheaper one) by editing the **Model** field on this node.

---

## Step 4: Understand the Other Nodes (No changes usually needed)

| Node | What it does |
|---|---|
| **RSS Feed Trigger2** | Checks a news feed every hour for new articles. By default it watches Google's AI blog feed. You can change the `feedUrl` to any other RSS feed you want to follow. |
| **Limit** | Makes sure only 3 new articles are processed per run, so you don't accidentally flood your blog or your AI budget. You can change this number. |
| **Basic LLM Chain** | Sends the article title/summary/link to the AI with detailed instructions on how to write an original, well-structured blog post in HTML. |
| **Code in JavaScript** | Cleans up the AI's output and pulls out the title, so it's ready to publish. |
| **Publish to Blogger** | Sends the finished post to your Blogger blog as a **draft** (it will NOT publish live automatically — you review and hit Publish yourself in Blogger). |

> 💡 If you'd like posts to publish live immediately instead of as drafts, change the `isDraft` value on the "Publish to Blogger" node from `true` to `false`. Start with drafts until you trust the output!

---

## Step 5: Customize the Writing Style (Optional)

Open the **"Basic LLM Chain"** node and look at the **Text** field — this is the instruction ("prompt") that tells the AI how to write. You can freely edit this to:

- Change the target audience
- Change the tone (more casual, more formal, etc.)
- Change the word count range
- Add your own blog's name/branding instructions

You don't need to touch anything else in this field unless you want to change how articles are written.

---

## Step 6: Test the Workflow

1. Click on the **"RSS Feed Trigger2"** node and click **"Fetch Test Event"** or **"Execute Node"** to pull in sample articles.
2. Click **"Execute Workflow"** at the bottom to run everything once, start to finish.
3. Check each node for a green checkmark (success) or red X (error).
4. Go to your Blogger dashboard → **Posts** → check the **Drafts** tab. You should see a new draft post waiting for you.

---

## Step 7: Turn On Automation

Once you're happy with the test results:

1. Toggle the workflow to **Active** (top right corner of the n8n editor).
2. The workflow will now automatically check the RSS feed every hour and generate/publish new draft posts on its own.

---

## 🔒 Notes on Safety & Costs

- Posts are published as **drafts by default** — nothing goes live without your review.
- Each AI-generated article uses OpenRouter credits — monitor your usage/balance on the OpenRouter dashboard.
- Always review AI-generated content before publishing live, both for accuracy and to make sure it reflects your voice.

---

## 🛠️ Troubleshooting

| Problem | Likely Fix |
|---|---|
| "Publish to Blogger" node fails with an auth error | Reconnect your Google account credential (Step 2c) — tokens can expire. |
| No drafts appear in Blogger | Double check your Blog ID is correct (Step 2d). |
| AI output looks cut off or malformed | Try a different/more capable model in the "OpenRouter Chat Model" node. |
| Workflow doesn't trigger automatically | Make sure the workflow is toggled **Active**, not just saved. |

---

You're all set! Once configured, this workflow will quietly generate fresh, original AI news blog drafts for you every hour, ready for your review and publishing.
