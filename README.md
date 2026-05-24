# PropVista — Real Estate Brokerage Platform 🏠

**Business Model:** Buyer → PropVista → Deal → 2% Commission from Builder

PropVista acts as the intermediary. Buyers never contact builders directly.
PropVista manages the full deal and earns 2% commission on every closed sale.

---

## 💼 Business Flow

```
Buyer sees property
       ↓
Clicks "Get Expert Help" → Fills Inquiry Form
       ↓
Lead saved in PropVista CRM
       ↓
PropVista team calls buyer (within 2 hours)
       ↓
PropVista arranges site visit (accompanies buyer)
       ↓
PropVista negotiates with builder
       ↓
Deal closes → PropVista earns 2% commission
```

**Builder contact is NEVER shared with buyer.**

---

## 📁 Pages

| Page | URL | Purpose |
|---|---|---|
| Homepage | `index.html` | Landing + Search |
| Properties | `pages/listings.html` | Browse listings |
| Property Detail | `pages/property.html` | Full detail + inquiry |
| **Inquiry Form** | `pages/inquiry.html` | Buyer contacts PropVista |
| Loan Calculator | `pages/loan.html` | EMI + bank comparison |
| Map View | `pages/map.html` | Map + nearby facilities |
| Visit Booking | `pages/booking.html` | Schedule site visit via PropVista |
| Chat | `pages/chat.html` | Chat with PropVista team only |
| **CRM Dashboard** | `pages/crm.html` | Lead pipeline + commission tracker |
| Login | `pages/login.html` | Sign in / Register |

---

## 🚀 Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "PropVista launch"
git remote add origin https://github.com/YOURNAME/propvista.git
git push -u origin main
```
Settings → Pages → Branch: main → Save

---

## ⚙️ Customize

Open `js/business.js` and change:
```js
const PV_BUSINESS = {
  whatsapp: "919999999999",  // ← Your WhatsApp number
  phone: "+91 99999 99999",  // ← Your phone
  email: "deals@propvista.in", // ← Your email
  commission: 0.02           // ← 2% (change if needed)
};
```

---

MIT License
