# EGEC Staff Portal - Deployment Package

A comprehensive internal HR and operations portal for EGEC staff, built with vanilla HTML/CSS/JS for easy deployment and maintenance.

## 🚀 Quick Deploy to Netlify

1. **Drag & Drop Deploy**:
   - Zip the entire `egec-portal-deploy` folder
   - Go to [Netlify](https://netlify.com) → "Deploy to Netlify" 
   - Drag the ZIP file to deploy instantly
   - Your portal will be live at `https://[random-name].netlify.app`

2. **Custom Domain Setup**:
   - In Netlify dashboard → Site settings → Domain management
   - Add custom domain: `portal.egec.nl` (or your preferred subdomain)
   - Follow DNS setup instructions

## 📁 Project Structure

```
egec-portal-deploy/
├── public/                   # Web root (deploy this folder)
│   ├── index.html           # Main portal entry point
│   ├── styles.css           # All portal styles
│   └── app.js               # Portal application logic
├── src/                     # Source components
│   ├── portal-pages.js      # Page definitions
│   └── components/          # Reusable components
├── assets/                  # Static assets
│   ├── images/             # Logo, backgrounds, photos
│   └── documents/          # Sample documents
├── config/                  # Configuration files
│   └── service-account.json # Google Sheets API credentials
├── docs/                    # Documentation
│   ├── SETUP.md            # Setup instructions
│   ├── BACKEND.md          # Backend integration guide
│   └── CUSTOMIZATION.md    # Customization guide
└── netlify.toml             # Netlify deployment config
```

## 🔐 Login Credentials (Demo)

The portal includes 5 demo accounts for testing:

| Email | Employee ID | Role | Access Level |
|-------|------------|------|-------------|
| `omar.farouk@egec.nl` | `EGEC-1015` | HR Director | Admin (full access) |
| `amira.hassan@egec.nl` | `EGEC-1042` | Project Manager | Manager (approvals) |
| `sanjay.iyer@egec.nl` | `EGEC-1078` | Senior Engineer | Staff |
| `layla.mansour@egec.nl` | `EGEC-1093` | BD Specialist | Staff |
| `joao.silva@egec.nl` | `EGEC-1108` | Procurement Officer | Staff |

## 🛠 Features Included

### ✅ Core Modules (Ready)
- **Dashboard** — Welcome strip, KPI cards, announcements, tasks, events
- **My Profile** — Complete employee information with Google Sheets integration
- **Staff Directory** — Searchable directory + organization chart
- **AI Chatbot** — 24/7 support with keyword responses
- **Attendance** — GPS tracking, time in/out, weekly/monthly reports
- **Leave Management** — Request workflows, balance tracking
- **Payroll & Benefits** — Payslip access, benefits enrollment
- **Documents Library** — HR policies, handbooks, forms
- **Document Requests** — Certificate requests, status tracking
- **Credentials & Qualifications** — Certifications with renewal alerts
- **Announcements** — Company-wide updates
- **Events & Calendar** — Shared calendar, meeting schedules
- **Performance & Goals** — OKR tracking, appraisals
- **Onboarding & Training** — Learning management, compliance
- **Internal Job Board** — Open positions, applications
- **Facilities** — Room booking, visitor management
- **IT & Systems** — Tech support, access management
- **Feedback & Surveys** — Anonymous feedback, pulse surveys
- **Compliance & Legal** — Code of conduct, audit records

### 🔒 Role-Based Access
- **Staff**: Core modules (profile, directory, leave, etc.)
- **Manager**: Staff modules + approval workflows
- **Admin**: All modules + HR admin panel + Google Sheets access

## 🔗 Google Sheets Integration

### Current State
- **Frontend**: Ready with service account integration
- **Backend**: Needs API layer for live data

### Next Steps for Live Integration
1. **Deploy API endpoint** (Apps Script or Netlify Function)
2. **Update Google Sheet permissions** for service account
3. **Replace demo data** with live API calls

See `docs/BACKEND.md` for detailed integration steps.

## 📱 Mobile Responsive
- Optimized for desktop, tablet, and mobile
- Touch-friendly navigation
- Responsive grid layouts

## 🎨 Brand Compliance
- **Colors**: Forest green `#2E482B`, Gold `#DFBC75`, Stone `#A29B8E`
- **Typography**: Poppins primary, Arial fallback
- **Logo**: EGEC triangular brand mark
- **Consistent** with brand manual specifications

## 🔧 Customization

### Adding New Modules
1. Add page definition to `src/portal-pages.js`
2. Add navigation item to `public/index.html`
3. Add styles to `public/styles.css`
4. Add routing logic to `public/app.js`

### Modifying Existing Pages
- Edit page HTML in `src/portal-pages.js`
- Update styles in `public/styles.css`
- Modify behavior in `public/app.js`

### Connecting Live Data
- Replace demo data objects in `app.js`
- Add API calls to Google Sheets service
- Update authentication flow for real accounts

## 📊 Analytics & Monitoring

### Recommended Setup
- **Google Analytics** for usage tracking
- **Hotjar** for user behavior analysis
- **Uptime monitoring** for availability alerts

## 🔒 Security Notes

- **Domain restriction**: Login limited to `@egec.nl` emails
- **Employee ID verification**: Two-factor authentication flow  
- **Role-based access**: Content filtered by user permissions
- **HTTPS only**: Enforced in production via Netlify
- **No sensitive data**: Demo content only, real credentials secured

## 🆘 Support

### For Technical Issues
- Contact: `support@egec.nl`
- Portal issues: Check browser console for errors
- Login problems: Verify email domain and Employee ID format

### For Content Updates
- HR announcements: Admin panel → Announcements
- Staff directory: Admin panel → Staff Management
- Policy documents: Admin panel → Document Library

---

**EGEC Staff Portal** — *Pursuing Partnerships, Transforming Ideas*  
Built for self-service. Designed for everyone.
