# 🇧🇩 Bangla.design - AI-Powered Website Builder for Bangladesh

Build beautiful websites and apps with AI - in Bengali or English. Powered by Cloudflare Workers and Google Gemini.

## ✨ Features

- 🇧🇩 **Full Bengali Support** - Build in your language
- 📱 **Mobile First** - Optimized for Bangladesh's mobile internet
- ⚡ **Lightning Fast** - Deployed on Cloudflare's global network
- 🤖 **AI Powered** - Powered by Google Gemini
- 💳 **Local Payments** - bKash, Nagad integration ready
- 🎨 **Beautiful UI** - Modern, clean design
- 🚀 **One-Click Deploy** - Deploy apps instantly
- 🔒 **Secure** - Enterprise-grade security

---

## 📋 Prerequisites

Before deploying, make sure you have:

1. **Cloudflare Account** (free)
   - Sign up at: https://dash.cloudflare.com/sign-up

2. **Cloudflare Workers Paid Plan** ($5/month)
   - Required for production deployment

3. **Workers for Platforms** ($5/month)
   - Go to: Workers & Pages → Plans → Purchase Workers for Platforms

4. **Advanced Certificate Manager** ($10/month)
   - Required for wildcard SSL (`*.bangla.design`)
   - Go to: Domain → SSL/TLS → Edge Certificates

5. **Google Gemini API Key** (Free to start)
   - Get it at: https://ai.google.dev/

6. **Domain** - bangla.design
   - Added to Cloudflare DNS

**Total Monthly Cost: ~$30-70/month** (including API usage)

---

## 🚀 Quick Start Deployment

### Step 1: Install Dependencies

```bash
# Install Bun (recommended) or use npm
curl -fsSL https://bun.sh/install | bash

# Install project dependencies
bun install
# or: npm install
```

### Step 2: Configure Environment Variables

```bash
# Copy the example file
cp .dev.vars.example .dev.vars

# Generate secrets
openssl rand -hex 32  # For JWT_SECRET
openssl rand -hex 32  # For WEBHOOK_SECRET
openssl rand -hex 32  # For SECRETS_ENCRYPTION_KEY

# Edit .dev.vars and fill in your values
nano .dev.vars
```

**Required variables in `.dev.vars`:**
```bash
GOOGLE_AI_STUDIO_API_KEY="your-gemini-api-key"
JWT_SECRET="generated-secret-1"
WEBHOOK_SECRET="generated-secret-2"
SECRETS_ENCRYPTION_KEY="generated-secret-3"
ALLOWED_EMAIL="your@email.com"
CUSTOM_DOMAIN="bangla.design"
```

### Step 3: Set Up Cloudflare Resources

#### 3.1 Login to Wrangler

```bash
npx wrangler login
```

#### 3.2 Create D1 Database

```bash
npx wrangler d1 create bangla-design-db
```

Copy the `database_id` from the output and update `wrangler.jsonc`:
```jsonc
"d1_databases": [
  {
    "binding": "DB",
    "database_name": "bangla-design-db",
    "database_id": "YOUR_DATABASE_ID_HERE"  // ← Paste here
  }
]
```

#### 3.3 Run Database Migrations

```bash
npx wrangler d1 migrations apply bangla-design-db
```

#### 3.4 Create R2 Bucket

```bash
npx wrangler r2 bucket create bangla-design-storage
```

#### 3.5 Create KV Namespace

```bash
npx wrangler kv:namespace create "BANGLA_DESIGN_KV"
```

Copy the `id` and update `wrangler.jsonc`:
```jsonc
"kv_namespaces": [
  {
    "binding": "KV",
    "id": "YOUR_KV_ID_HERE"  // ← Paste here
  }
]
```

#### 3.6 Create Workers for Platforms Dispatch Namespace

```bash
npx wrangler dispatch-namespace create bangla-design-apps
```

### Step 4: Configure DNS

In Cloudflare Dashboard → bangla.design → DNS:

**Add Wildcard CNAME:**
```
Type: CNAME
Name: *
Target: bangla.design
Proxy: ON (🟠 orange cloud)
TTL: Auto
```

### Step 5: Deploy to Cloudflare

```bash
# Deploy to production
bun run deploy
# or: npm run deploy
```

### Step 6: Map Custom Domain

1. Go to Cloudflare Dashboard → Workers & Pages
2. Click on your deployed worker (`bangla-design`)
3. Go to: Settings → Domains & Routes
4. Click "Add Custom Domain"
5. Enter: `bangla.design`
6. Click "Add Domain"
7. Wait for SSL to activate (2-5 minutes)

### Step 7: Test Your Deployment

Visit: `https://bangla.design`

You should see the Bangla.design landing page! 🎉

---

## 🛠️ Local Development

```bash
# Start development server
bun run dev
# or: npm run dev

# Visit: http://localhost:8787
```

---

## 📁 Project Structure

```
bangla-design/
├── src/
│   ├── i18n/              # Language files (Bengali + English)
│   │   ├── locales/
│   │   │   ├── bn.json    # Bengali translations
│   │   │   └── en.json    # English translations
│   │   └── index.ts       # i18n configuration
│   ├── components/        # React components
│   ├── pages/            # Application pages
│   ├── styles/           # CSS and Tailwind styles
│   └── index.ts          # Worker entry point
├── public/               # Static assets
├── migrations/           # D1 database migrations
├── wrangler.jsonc        # Cloudflare configuration
├── package.json          # Dependencies
├── tailwind.config.js    # Tailwind configuration
└── tsconfig.json         # TypeScript configuration
```

---

## 🌐 Environment Variables Reference

### Required
- `GOOGLE_AI_STUDIO_API_KEY` - Gemini API key
- `JWT_SECRET` - JWT signing secret (32+ chars)
- `WEBHOOK_SECRET` - Webhook authentication
- `SECRETS_ENCRYPTION_KEY` - Encryption key
- `ALLOWED_EMAIL` - Admin email
- `CUSTOM_DOMAIN` - Your domain (bangla.design)

### Optional
- `ANTHROPIC_API_KEY` - Claude API (alternative AI)
- `OPENAI_API_KEY` - OpenAI API (alternative AI)
- `GOOGLE_CLIENT_ID` - Google OAuth
- `GOOGLE_CLIENT_SECRET` - Google OAuth secret
- `GITHUB_CLIENT_ID` - GitHub OAuth
- `GITHUB_CLIENT_SECRET` - GitHub OAuth secret
- `ENABLE_PUBLIC_SIGNUP` - Allow public signups (true/false)

---

## 🎨 Customization

### Change Branding

Edit `wrangler.jsonc`:
```jsonc
"vars": {
  "APP_NAME": "Your App Name",
  "APP_DESCRIPTION": "Your description"
}
```

### Add More Languages

1. Create new locale file: `src/i18n/locales/hi.json`
2. Add to `src/i18n/index.ts`
3. Update `SUPPORTED_LANGUAGES` in `wrangler.jsonc`

### Customize Colors

Edit `tailwind.config.js`:
```javascript
theme: {
  extend: {
    colors: {
      'brand-green': '#006A4E',  // Your color
      'brand-red': '#F42A41',    // Your color
    }
  }
}
```

---

## 🔧 Troubleshooting

### "Database not found"
```bash
# Make sure you created the D1 database
npx wrangler d1 create bangla-design-db

# Run migrations
npx wrangler d1 migrations apply bangla-design-db
```

### "Dispatch namespace not found"
```bash
# Create the dispatch namespace
npx wrangler dispatch-namespace create bangla-design-apps
```

### "SSL Certificate not activating"
- Make sure Advanced Certificate Manager is enabled
- Check wildcard CNAME record exists: `*.bangla.design`
- Wait up to 30 minutes for certificate issuance

### "Preview apps not loading"
- Verify wildcard DNS is set up correctly
- Check ACM is active
- Ensure proxy is ON (orange cloud)

---

## 📊 Monitoring & Analytics

### View Logs
```bash
npx wrangler tail
```

### Check Analytics
Go to: Cloudflare Dashboard → Workers & Pages → Your Worker → Analytics

---

## 🚀 Deployment Checklist

- [ ] Cloudflare account created
- [ ] Workers Paid plan enabled ($5/month)
- [ ] Workers for Platforms enabled ($5/month)
- [ ] Advanced Certificate Manager enabled ($10/month)
- [ ] Gemini API key obtained
- [ ] Domain added to Cloudflare
- [ ] Dependencies installed (`bun install`)
- [ ] Environment variables configured (`.dev.vars`)
- [ ] D1 database created
- [ ] R2 bucket created
- [ ] KV namespace created
- [ ] Dispatch namespace created
- [ ] Wildcard DNS configured (`*.bangla.design`)
- [ ] Worker deployed (`bun run deploy`)
- [ ] Custom domain mapped
- [ ] SSL certificate active
- [ ] Site tested and working

---

## 📝 License

MIT License - see LICENSE file

---

## 🤝 Support

- **Documentation:** https://bangla.design/docs
- **Email:** support@bangla.design
- **GitHub Issues:** Report bugs and feature requests

---

## 🇧🇩 Made with ❤️ in Bangladesh

Built for Bangladesh's growing developer community. Let's build the future together!

---

**Ready to deploy? Follow the steps above and you'll be live in 30 minutes!** 🚀
