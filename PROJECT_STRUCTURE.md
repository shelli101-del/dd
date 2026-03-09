# 📁 BANGLA.DESIGN PROJECT STRUCTURE

**Understanding all the files in this project**

---

## 🗂️ ROOT LEVEL FILES

### Configuration Files

| File | Purpose | Required? |
|------|---------|-----------|
| `package.json` | Project dependencies and scripts | ✅ Required |
| `wrangler.jsonc` | Cloudflare Workers configuration | ✅ Required |
| `tailwind.config.js` | Tailwind CSS styling configuration | ✅ Required |
| `tsconfig.json` | TypeScript compiler settings | ✅ Required |
| `postcss.config.js` | CSS processing configuration | ✅ Required |
| `.gitignore` | Files to exclude from Git | Recommended |

### Environment Files

| File | Purpose | Required? |
|------|---------|-----------|
| `.dev.vars.example` | Template for environment variables | Reference only |
| `.dev.vars` | Your actual secrets (NOT in Git) | ✅ Required |
| `.prod.vars` | Production secrets (optional) | Optional |

### Documentation Files

| File | Purpose | Start Here? |
|------|---------|-------------|
| `README.md` | Complete project documentation | ✅ Start here |
| `QUICK_START.md` | Fast deployment guide (20 min) | Best for speed |
| `DEPLOYMENT_GUIDE.md` | Detailed step-by-step guide | Most thorough |
| `DEPLOYMENT_CHECKLIST.md` | Checklist to track progress | Print & use |
| `PROJECT_STRUCTURE.md` | This file - explains structure | Reference |

---

## 📂 DIRECTORY STRUCTURE

```
bangla-design/
│
├── 📄 Configuration Files (Root)
│   ├── package.json              # Dependencies
│   ├── wrangler.jsonc            # Cloudflare config
│   ├── tailwind.config.js        # Styling config
│   ├── tsconfig.json             # TypeScript config
│   ├── postcss.config.js         # CSS processing
│   └── .gitignore                # Git exclusions
│
├── 🔐 Environment Files (Root)
│   ├── .dev.vars.example         # Template
│   └── .dev.vars                 # Your secrets (create this)
│
├── 📚 Documentation (Root)
│   ├── README.md                 # Main documentation
│   ├── QUICK_START.md            # Fast guide
│   ├── DEPLOYMENT_GUIDE.md       # Detailed guide
│   ├── DEPLOYMENT_CHECKLIST.md   # Checklist
│   └── PROJECT_STRUCTURE.md      # This file
│
├── 📁 src/                       # Source code
│   │
│   ├── 📁 i18n/                  # Internationalization
│   │   ├── index.ts              # i18n configuration
│   │   └── locales/              # Language files
│   │       ├── en.json           # English translations
│   │       └── bn.json           # Bengali translations
│   │
│   ├── 📁 components/            # React components (you'll add)
│   │   ├── LandingPage.tsx       # Homepage
│   │   ├── Builder.tsx           # AI builder interface
│   │   ├── Navbar.tsx            # Navigation
│   │   └── Footer.tsx            # Footer
│   │
│   ├── 📁 pages/                 # Application pages (you'll add)
│   │   ├── Home.tsx              # Home page
│   │   ├── Dashboard.tsx         # User dashboard
│   │   └── Auth.tsx              # Auth pages
│   │
│   ├── 📁 styles/                # CSS styles (you'll add)
│   │   └── global.css            # Global styles
│   │
│   ├── 📁 lib/                   # Utility functions (you'll add)
│   │   ├── auth.ts               # Authentication helpers
│   │   └── api.ts                # API helpers
│   │
│   └── index.ts                  # Worker entry point (you'll create)
│
├── 📁 public/                    # Static assets (create this)
│   ├── logo.svg                  # Your logo
│   ├── favicon.ico               # Favicon
│   └── images/                   # Image assets
│
├── 📁 migrations/                # Database migrations (you'll create)
│   └── 0001_initial.sql          # Initial DB schema
│
└── 📁 scripts/                   # Helper scripts (optional)
    └── setup.js                  # Setup automation
```

---

## 📋 FILE DETAILS

### `package.json`
**What:** Lists all dependencies and npm scripts  
**When to edit:** When adding new packages  
**Key scripts:**
- `bun run dev` - Local development
- `bun run deploy` - Deploy to Cloudflare
- `bun run db:migrate` - Run database migrations

### `wrangler.jsonc`
**What:** Cloudflare Workers configuration  
**When to edit:**
- After creating D1 database (add database_id)
- After creating KV namespace (add namespace id)
- To change app name or settings  
**Critical fields:**
- `name` - Your worker name
- `d1_databases` - Database connection
- `kv_namespaces` - KV storage
- `vars` - Environment variables

### `.dev.vars`
**What:** Your secret keys and configuration  
**When to edit:** Initial setup, when keys change  
**⚠️ NEVER commit this file to Git!**  
**Required values:**
- `GOOGLE_AI_STUDIO_API_KEY`
- `JWT_SECRET`
- `WEBHOOK_SECRET`
- `SECRETS_ENCRYPTION_KEY`
- `ALLOWED_EMAIL`
- `CUSTOM_DOMAIN`

### `tailwind.config.js`
**What:** Styling configuration  
**When to edit:**
- Changing brand colors
- Adding custom fonts
- Modifying responsive breakpoints  
**Key sections:**
- `colors` - Brand color palette
- `fontFamily` - Bengali + English fonts
- `screens` - Mobile-first breakpoints

### `src/i18n/`
**What:** Language support system  
**Files:**
- `index.ts` - i18n setup and configuration
- `locales/en.json` - English translations
- `locales/bn.json` - Bengali translations  
**When to edit:**
- Adding new text to the app
- Supporting additional languages

---

## 🎯 WHAT YOU NEED TO CREATE

The package includes the core configuration. You'll need to add:

### 1. Worker Entry Point
**File:** `src/index.ts`  
**Purpose:** Main Cloudflare Worker code  
**Handles:** Routing, API endpoints, AI integration

### 2. React Components
**Directory:** `src/components/`  
**Examples:**
- `LandingPage.tsx` - Homepage with Bengali/English
- `Builder.tsx` - AI builder interface
- `Navbar.tsx` - Navigation with language switcher
- `Footer.tsx` - Footer component

### 3. Database Migrations
**Directory:** `migrations/`  
**File:** `0001_initial.sql`  
**Purpose:** Database schema for users, apps, etc.

### 4. Static Assets
**Directory:** `public/`  
**Files:**
- Logo (SVG)
- Favicon
- Images
- Fonts (if self-hosting)

---

## 🔄 WORKFLOW

### Development Process

1. **Edit code** in `src/`
2. **Test locally** with `bun run dev`
3. **Deploy** with `bun run deploy`
4. **Check live site** at bangla.design

### Adding New Features

1. **Create component** in `src/components/`
2. **Add translations** in `src/i18n/locales/*.json`
3. **Update styles** in Tailwind if needed
4. **Test locally**
5. **Deploy**

### Database Changes

1. **Create migration** in `migrations/`
2. **Test locally** with Wrangler
3. **Apply migration** with `bun run db:migrate`
4. **Verify** in Cloudflare dashboard

---

## 📝 IMPORTANT NOTES

### Files You MUST Create

- [ ] `src/index.ts` - Worker entry point
- [ ] `src/components/*` - UI components
- [ ] `migrations/0001_initial.sql` - Database schema
- [ ] `public/logo.svg` - Your logo

### Files Already Configured

- [x] `package.json` - All dependencies listed
- [x] `wrangler.jsonc` - Worker config (needs IDs filled in)
- [x] `tailwind.config.js` - Styling ready
- [x] `src/i18n/*` - Languages configured
- [x] `.dev.vars.example` - Template ready

### Files You Should NOT Edit (Unless You Know What You're Doing)

- `tsconfig.json` - TypeScript config
- `postcss.config.js` - CSS processing
- `.gitignore` - Git exclusions

---

## 🎨 CUSTOMIZATION POINTS

### Easy Customizations

1. **Colors:** Edit `tailwind.config.js`
2. **Text:** Edit `src/i18n/locales/*.json`
3. **Logo:** Replace `public/logo.svg`
4. **Fonts:** Update `tailwind.config.js` fontFamily

### Medium Customizations

1. **Add features:** Create new components
2. **Change layout:** Modify component structure
3. **Add pages:** Create in `src/pages/`

### Advanced Customizations

1. **Database schema:** Create migrations
2. **API routes:** Modify `src/index.ts`
3. **AI prompts:** Customize AI behavior

---

## 🆘 WHEN YOU GET STUCK

**Can't find a file?**
→ Check this guide for where it should be

**Need to change something?**
→ Find the relevant section above

**Breaking changes?**
→ Check Git history: `git log`

**Want to start over?**
→ Re-extract the original zip file

---

## 📞 QUICK REFERENCE

**Deploy:** `bun run deploy`  
**Dev Mode:** `bun run dev`  
**Logs:** `npx wrangler tail`  
**DB Migrate:** `bun run db:migrate`

**Config Files:** Root directory  
**Source Code:** `src/` directory  
**Languages:** `src/i18n/locales/`  
**Styles:** `tailwind.config.js`

---

**Happy building! 🇧🇩🚀**
