# ⚡ QUICK START - Deploy in 20 Minutes

**The fastest path to get Bangla.design running on bangla.design**

---

## ✅ Prerequisites (Have These Ready)

- [ ] Cloudflare account
- [ ] bangla.design domain added to Cloudflare
- [ ] Credit card for Cloudflare services ($20/month)
- [ ] Google account (for Gemini API - free)

---

## 🚀 SPEED RUN

### 1️⃣ Get Gemini API Key (2 min)
```
Visit: https://ai.google.dev/
Click: "Get API Key"
Copy: AIzaSy...
```

### 2️⃣ Enable Cloudflare Services (5 min)
```
Dashboard → Workers & Pages → Plans
✅ Buy Workers Paid ($5/month)
✅ Buy Workers for Platforms ($5/month)

Dashboard → bangla.design → SSL/TLS → Edge Certificates
✅ Buy Advanced Certificate Manager ($10/month)
```

### 3️⃣ Install & Configure (5 min)
```bash
# Install Bun
curl -fsSL https://bun.sh/install | bash

# Extract files and navigate
cd bangla-design

# Install dependencies
bun install

# Generate secrets
openssl rand -hex 32  # Copy for JWT_SECRET
openssl rand -hex 32  # Copy for WEBHOOK_SECRET
openssl rand -hex 32  # Copy for SECRETS_ENCRYPTION_KEY

# Configure
cp .dev.vars.example .dev.vars
nano .dev.vars  # Fill in your values
```

**In .dev.vars, set:**
```
GOOGLE_AI_STUDIO_API_KEY="your-gemini-key"
JWT_SECRET="first-secret"
WEBHOOK_SECRET="second-secret"
SECRETS_ENCRYPTION_KEY="third-secret"
ALLOWED_EMAIL="your@email.com"
CUSTOM_DOMAIN="bangla.design"
```

### 4️⃣ Create Resources (5 min)
```bash
# Login
npx wrangler login

# Create database
npx wrangler d1 create bangla-design-db
# Copy database_id and paste in wrangler.jsonc

# Migrate database
npx wrangler d1 migrations apply bangla-design-db --remote

# Create storage
npx wrangler r2 bucket create bangla-design-storage

# Create KV
npx wrangler kv:namespace create "BANGLA_DESIGN_KV"
# Copy id and paste in wrangler.jsonc

# Create dispatch namespace
npx wrangler dispatch-namespace create bangla-design-apps
```

### 5️⃣ Configure DNS (2 min)
```
Dashboard → bangla.design → DNS → Add Record
Type: CNAME
Name: *
Target: bangla.design
Proxy: ON (orange)
```

### 6️⃣ DEPLOY! (1 min)
```bash
bun run deploy
```

### 7️⃣ Map Domain (2 min)
```
Dashboard → Workers & Pages → bangla-design
Settings → Domains → Add Custom Domain
Domain: bangla.design
```

---

## ✅ DONE!

Visit: **https://bangla.design**

---

## 🆘 If Something Breaks

Check: `DEPLOYMENT_GUIDE.md` for detailed troubleshooting

---

**Total Time: ~20 minutes**
**Total Cost: ~$30-70/month**

Let's go! 🇧🇩🚀
