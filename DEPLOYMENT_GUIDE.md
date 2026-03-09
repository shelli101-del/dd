# 🚀 BANGLA.DESIGN DEPLOYMENT GUIDE

**Complete step-by-step guide to deploy Bangla.design to Cloudflare Workers**

Estimated time: 30-45 minutes

---

## 📋 BEFORE YOU START

### What You Need:

1. ✅ Cloudflare account (free)
2. ✅ Domain: bangla.design (added to Cloudflare)
3. ✅ Credit card for paid Cloudflare services
4. ✅ Computer with terminal access
5. ✅ Basic command line knowledge

### Total Monthly Cost:
- Cloudflare Workers Paid: $5/month
- Workers for Platforms: $5/month
- Advanced Certificate Manager: $10/month
- Google Gemini API: ~$10-50/month (usage-based)
- **Total: ~$30-70/month**

---

## 🎯 PART 1: GET API KEYS & ENABLE SERVICES (15 minutes)

### Step 1.1: Get Google Gemini API Key

1. Go to: https://ai.google.dev/
2. Click "Get API Key in Google AI Studio"
3. Sign in with your Google account
4. Click "Create API Key"
5. Select "Create API key in new project"
6. **Copy the API key** (starts with `AIzaSy...`)
7. Save it in a text file temporarily

**✅ Result:** You have your Gemini API key

---

### Step 1.2: Enable Cloudflare Workers Paid Plan

1. Go to: https://dash.cloudflare.com/
2. Sign in to your account
3. Click "Workers & Pages" in left sidebar
4. Click "Plans" tab
5. Under "Workers Paid", click "Purchase"
6. Confirm payment ($5/month)

**✅ Result:** Workers Paid plan is active

---

### Step 1.3: Enable Workers for Platforms

1. Still on Workers & Pages → Plans page
2. Scroll to "Workers for Platforms"
3. Click "Purchase" ($5/month)
4. Confirm payment

**✅ Result:** Workers for Platforms is active

---

### Step 1.4: Enable Advanced Certificate Manager

1. In Cloudflare dashboard, click on "bangla.design" domain
2. Go to SSL/TLS → Edge Certificates
3. Scroll to "Advanced Certificate Manager"
4. Click "Order Advanced Certificates"
5. Configure:
   - Hostnames: `bangla.design` and `*.bangla.design`
   - Validation: HTTP
   - Validity: 1 year
6. Click "Order Certificate" ($10/month)
7. Wait 5-15 minutes for certificate to be issued

**✅ Result:** ACM is active, wildcard SSL certificate is being issued

---

## 🛠️ PART 2: INSTALL & CONFIGURE (10 minutes)

### Step 2.1: Install Bun (Package Manager)

**On Mac/Linux:**
```bash
curl -fsSL https://bun.sh/install | bash
```

**On Windows:**
```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

**Verify installation:**
```bash
bun --version
```

**✅ Result:** Bun is installed

---

### Step 2.2: Extract Bangla.design Files

1. Extract the `bangla-design.zip` file you downloaded
2. Open terminal/command prompt
3. Navigate to the extracted folder:
```bash
cd path/to/bangla-design
```

---

### Step 2.3: Install Dependencies

```bash
bun install
```

**This will take 2-3 minutes.** You'll see packages being installed.

**✅ Result:** All dependencies installed

---

### Step 2.4: Configure Environment Variables

**Generate secrets:**

```bash
# Run these commands one by one and save the outputs
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
```

**Copy the example file:**
```bash
cp .dev.vars.example .dev.vars
```

**Edit .dev.vars file:**
```bash
# Use your favorite text editor
nano .dev.vars
# or: code .dev.vars (if using VS Code)
# or: open with any text editor
```

**Fill in these values:**
```env
GOOGLE_AI_STUDIO_API_KEY="AIzaSy..." # Your Gemini key from Step 1.1
JWT_SECRET="first-openssl-output"
WEBHOOK_SECRET="second-openssl-output"
SECRETS_ENCRYPTION_KEY="third-openssl-output"
ALLOWED_EMAIL="your@email.com"
CUSTOM_DOMAIN="bangla.design"
SANDBOX_INSTANCE_TYPE="standard-3"
```

**Save the file.**

**✅ Result:** Environment configured

---

## ☁️ PART 3: CREATE CLOUDFLARE RESOURCES (10 minutes)

### Step 3.1: Login to Cloudflare

```bash
npx wrangler login
```

This will:
1. Open browser
2. Ask you to authorize
3. Click "Allow"
4. Return to terminal

**✅ Result:** Logged in to Cloudflare

---

### Step 3.2: Create D1 Database

```bash
npx wrangler d1 create bangla-design-db
```

**Copy the output** - you'll see something like:
```
database_id = "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
```

**Edit `wrangler.jsonc` file:**
Find this section:
```jsonc
"d1_databases": [
  {
    "binding": "DB",
    "database_name": "bangla-design-db",
    "database_id": "YOUR_D1_DATABASE_ID"  // ← Replace this
  }
]
```

Replace `YOUR_D1_DATABASE_ID` with your actual database ID.

**✅ Result:** D1 database created and configured

---

### Step 3.3: Run Database Migrations

```bash
npx wrangler d1 migrations apply bangla-design-db --remote
```

Type `y` when prompted.

**✅ Result:** Database schema created

---

### Step 3.4: Create R2 Storage Bucket

```bash
npx wrangler r2 bucket create bangla-design-storage
```

**✅ Result:** R2 bucket created

---

### Step 3.5: Create KV Namespace

```bash
npx wrangler kv:namespace create "BANGLA_DESIGN_KV"
```

**Copy the output** - you'll see:
```
id = "1234567890abcdef1234567890abcdef"
```

**Edit `wrangler.jsonc` file:**
Find this section:
```jsonc
"kv_namespaces": [
  {
    "binding": "KV",
    "id": "YOUR_KV_NAMESPACE_ID"  // ← Replace this
  }
]
```

Replace `YOUR_KV_NAMESPACE_ID` with your actual KV ID.

**✅ Result:** KV namespace created and configured

---

### Step 3.6: Create Dispatch Namespace

```bash
npx wrangler dispatch-namespace create bangla-design-apps
```

**✅ Result:** Dispatch namespace created for user apps

---

## 🌐 PART 4: CONFIGURE DNS (5 minutes)

### Step 4.1: Add Wildcard CNAME Record

1. Go to: https://dash.cloudflare.com/
2. Click on "bangla.design" domain
3. Go to DNS → Records
4. Click "Add record"
5. Fill in:
   - **Type:** CNAME
   - **Name:** `*`
   - **Target:** `bangla.design`
   - **Proxy status:** Proxied (orange cloud must be ON)
   - **TTL:** Auto
6. Click "Save"

**✅ Result:** Wildcard DNS configured for preview apps

---

## 🚀 PART 5: DEPLOY! (5 minutes)

### Step 5.1: Deploy to Cloudflare

```bash
bun run deploy
```

**You'll see:**
- Building project...
- Uploading...
- Deploying...
- ✅ Published bangla-design

**Copy the Worker URL** from the output (something like `https://bangla-design.your-subdomain.workers.dev`)

**✅ Result:** Worker deployed!

---

### Step 5.2: Map Custom Domain

1. Go to: https://dash.cloudflare.com/
2. Click "Workers & Pages"
3. Click on "bangla-design" worker
4. Go to "Settings" → "Domains & Routes"
5. Click "Add Custom Domain"
6. Enter: `bangla.design`
7. Click "Add Domain"
8. Wait 2-5 minutes for SSL to activate

**✅ Result:** Custom domain mapped

---

## ✅ PART 6: TEST YOUR DEPLOYMENT (5 minutes)

### Step 6.1: Visit Your Site

1. Open browser
2. Go to: https://bangla.design
3. You should see the Bangla.design homepage!

**✅ Result:** Site is live!

---

### Step 6.2: Test Sign In

1. Click "Sign Up" or "Sign In"
2. Use the email you set in `ALLOWED_EMAIL`
3. Try to sign in

---

### Step 6.3: Test AI Generation

1. After signing in, try typing:
   - "Create a simple todo list app"
   - "Build a calculator"
2. Click "Generate"
3. Wait for AI to generate the app
4. Preview should appear

**✅ Result:** Everything works!

---

## 🎉 CONGRATULATIONS!

**Bangla.design is now LIVE at https://bangla.design!**

---

## 🔧 TROUBLESHOOTING

### Problem: "Can't find database"
**Solution:**
```bash
# Re-create database
npx wrangler d1 create bangla-design-db
# Update wrangler.jsonc with the new ID
# Run migrations again
npx wrangler d1 migrations apply bangla-design-db --remote
```

---

### Problem: "Preview apps not loading"
**Solution:**
- Wait 30 minutes for wildcard SSL to propagate
- Check DNS record: `*.bangla.design` exists
- Verify ACM certificate is "Active" in SSL/TLS settings

---

### Problem: "AI not generating"
**Solution:**
- Verify Gemini API key is correct in `.dev.vars`
- Check API quota: https://aistudio.google.com/app/apikey
- Try with a simple prompt first

---

### Problem: "Custom domain not working"
**Solution:**
- Check DNS is set up correctly
- Wait 5-10 minutes for DNS propagation
- Clear browser cache
- Try incognito/private mode

---

## 📞 NEED HELP?

If you're stuck:
1. Check the error message carefully
2. Review the step you're on
3. Google the specific error
4. Ask in Cloudflare Discord: https://discord.gg/cloudflaredev

---

## 🎯 NEXT STEPS

Now that you're deployed:

1. **Customize branding** - Edit colors, logos
2. **Add more features** - Implement bKash/Nagad payments
3. **Market your platform** - Share on social media
4. **Get users** - Invite people to test

---

**You did it! Welcome to Bangla.design! 🇧🇩🚀**
