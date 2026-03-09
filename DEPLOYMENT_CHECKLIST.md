# ✅ BANGLA.DESIGN DEPLOYMENT CHECKLIST

**Print this and check off each item as you complete it!**

---

## 🎯 PHASE 1: PREREQUISITES

- [ ] Cloudflare account created
- [ ] bangla.design domain registered
- [ ] bangla.design added to Cloudflare DNS
- [ ] Credit card added to Cloudflare account
- [ ] Google account ready (for Gemini API)
- [ ] Terminal/Command Line access
- [ ] Text editor installed (VS Code, Sublime, etc.)

---

## 💳 PHASE 2: ENABLE PAID SERVICES

- [ ] Cloudflare Workers Paid Plan enabled ($5/month)
- [ ] Workers for Platforms enabled ($5/month)
- [ ] Advanced Certificate Manager enabled ($10/month)
- [ ] Wildcard SSL certificate ordered (*.bangla.design)
- [ ] Certificate status: Active (wait 5-30 min)

---

## 🔑 PHASE 3: GET API KEYS

- [ ] Google Gemini API key obtained
- [ ] API key saved securely
- [ ] API key tested (visit ai.google.dev)

---

## 📦 PHASE 4: INSTALL SOFTWARE

- [ ] Bun installed (`bun --version` works)
- [ ] Project files extracted
- [ ] Navigated to bangla-design folder in terminal
- [ ] Dependencies installed (`bun install`)

---

## ⚙️ PHASE 5: GENERATE SECRETS

- [ ] JWT_SECRET generated (`openssl rand -hex 32`)
- [ ] WEBHOOK_SECRET generated (`openssl rand -hex 32`)
- [ ] SECRETS_ENCRYPTION_KEY generated (`openssl rand -hex 32`)
- [ ] All secrets saved in text file

---

## 📝 PHASE 6: CONFIGURE ENVIRONMENT

- [ ] `.dev.vars` file created (copied from `.dev.vars.example`)
- [ ] GOOGLE_AI_STUDIO_API_KEY added
- [ ] JWT_SECRET added
- [ ] WEBHOOK_SECRET added
- [ ] SECRETS_ENCRYPTION_KEY added
- [ ] ALLOWED_EMAIL set to your email
- [ ] CUSTOM_DOMAIN set to bangla.design
- [ ] File saved

---

## ☁️ PHASE 7: CLOUDFLARE RESOURCES

- [ ] Logged in to Wrangler (`npx wrangler login`)
- [ ] D1 database created (`bangla-design-db`)
- [ ] Database ID copied
- [ ] Database ID pasted in `wrangler.jsonc`
- [ ] Database migrations applied
- [ ] R2 bucket created (`bangla-design-storage`)
- [ ] KV namespace created
- [ ] KV namespace ID copied
- [ ] KV namespace ID pasted in `wrangler.jsonc`
- [ ] Dispatch namespace created (`bangla-design-apps`)

---

## 🌐 PHASE 8: DNS CONFIGURATION

- [ ] Logged into Cloudflare Dashboard
- [ ] Navigated to bangla.design → DNS
- [ ] Added CNAME record:
  - Type: CNAME
  - Name: *
  - Target: bangla.design
  - Proxy: ON (orange cloud)
- [ ] Record saved
- [ ] DNS propagation started (may take up to 1 hour)

---

## 🚀 PHASE 9: DEPLOYMENT

- [ ] Ran `bun run deploy`
- [ ] Deployment completed successfully
- [ ] Worker URL noted (https://bangla-design.xxx.workers.dev)
- [ ] Worker URL tested in browser

---

## 🌍 PHASE 10: CUSTOM DOMAIN

- [ ] Navigated to Workers & Pages in Cloudflare
- [ ] Clicked on bangla-design worker
- [ ] Went to Settings → Domains & Routes
- [ ] Added custom domain: bangla.design
- [ ] SSL certificate status: Active
- [ ] Custom domain tested in browser

---

## ✅ PHASE 11: TESTING

- [ ] Visited https://bangla.design
- [ ] Homepage loads correctly
- [ ] Can switch between English and Bengali
- [ ] Sign up page works
- [ ] Can sign in with ALLOWED_EMAIL
- [ ] Can enter a prompt
- [ ] AI generates code
- [ ] Preview loads
- [ ] Can deploy generated app
- [ ] Preview subdomain works (app123.bangla.design)

---

## 🎨 PHASE 12: CUSTOMIZATION (Optional)

- [ ] Logo replaced
- [ ] Colors customized in `tailwind.config.js`
- [ ] Brand name updated in `wrangler.jsonc`
- [ ] Additional translations added
- [ ] Social login configured (Google/GitHub OAuth)
- [ ] Analytics added
- [ ] Error tracking set up (Sentry, etc.)

---

## 📊 PHASE 13: MONITORING

- [ ] Cloudflare Analytics reviewed
- [ ] Usage limits checked
- [ ] Billing alerts set up
- [ ] Logs reviewed (`npx wrangler tail`)
- [ ] Performance metrics checked

---

## 🎉 PHASE 14: LAUNCH

- [ ] Final testing completed
- [ ] All features working
- [ ] Documentation reviewed
- [ ] Backup plan ready
- [ ] Support email set up
- [ ] Social media accounts created
- [ ] Launch announcement prepared
- [ ] **SITE IS LIVE!** 🚀

---

## 📞 SUPPORT CONTACTS

**Cloudflare Support:**
- Dashboard: https://dash.cloudflare.com/
- Community: https://community.cloudflare.com/
- Discord: https://discord.gg/cloudflaredev

**Google AI Support:**
- Gemini API Docs: https://ai.google.dev/docs
- API Keys: https://aistudio.google.com/app/apikey

**Project Documentation:**
- README.md - Full documentation
- DEPLOYMENT_GUIDE.md - Detailed deployment steps
- QUICK_START.md - Fast deployment guide

---

## 🔄 REGULAR MAINTENANCE

**Weekly:**
- [ ] Check analytics
- [ ] Review error logs
- [ ] Test main features
- [ ] Monitor costs

**Monthly:**
- [ ] Review billing
- [ ] Update dependencies
- [ ] Check for security updates
- [ ] Backup database

**Quarterly:**
- [ ] Performance optimization
- [ ] Feature additions
- [ ] User feedback review
- [ ] Marketing push

---

**Completion Date: _______________**

**Deployed By: _______________**

**Notes:**
_________________________________
_________________________________
_________________________________
_________________________________

---

**🎉 CONGRATULATIONS ON YOUR DEPLOYMENT! 🇧🇩**
