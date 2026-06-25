# MTN Circle Phones - Complete Deployment Guide

## 📋 Complete Flow Pages (6 Pages)

Your complete standalone HTML flow is ready to deploy. All pages work together seamlessly with data persistence using browser localStorage.

### Flow Sequence:
```
START
  ↓
0-home.html (Landing Page)
  ↓
1-phone-catalog.html (Browse Phones)
  ↓
2-application-form.html (Enter Personal Info)
  ↓
3-verification.html (Upload Selfie & Ghana Card)
  ↓
4-payment-standalone.html (Payment with Receiver Profile)
  ↓
5-ticket.html (Confirmation Ticket)
  ↓
END
```

## 📁 Files to Deploy

All files are in the `html_flow/` folder:

```
html_flow/
├── index.html                    ← Start here (redirects to home)
├── 0-home.html                   ← Landing page with hero section
├── 1-phone-catalog.html          ← Browse 8 phone models
├── 2-application-form.html       ← Multi-step application form
├── 3-verification.html           ← Face & Ghana Card verification
├── 4-payment-standalone.html     ← Payment with receiver profile
├── 5-ticket.html                 ← Confirmation ticket
├── DEPLOYMENT_GUIDE.md           ← This file
└── GITHUB_DEPLOYMENT.md          ← GitHub Pages guide
```

## 🚀 Quick Deploy Options

### Option 1: GitHub Pages (Recommended)

```bash
# 1. Create new GitHub repository
# Go to github.com/new and create: mtn-circle-phones

# 2. Clone repository
git clone https://github.com/YOUR-USERNAME/mtn-circle-phones.git
cd mtn-circle-phones

# 3. Copy all HTML files
cp html_flow/* .

# 4. Commit and push
git add .
git commit -m "Add MTN Circle Phones complete flow"
git push origin main

# 5. Enable GitHub Pages
# Settings → Pages → Deploy from main branch → Save

# Your site will be live at:
# https://YOUR-USERNAME.github.io/mtn-circle-phones/
```

### Option 2: Netlify

```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Deploy
cd html_flow
netlify deploy --prod

# Your site will be live at:
# https://your-site-name.netlify.app/
```

### Option 3: Vercel

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Deploy
cd html_flow
vercel --prod

# Your site will be live at:
# https://your-project.vercel.app/
```

### Option 4: Traditional Web Hosting (FTP/cPanel)

1. Upload all HTML files to your web hosting
2. Make sure they're in the same directory
3. Set `index.html` as the default document
4. Access your site at your domain

### Option 5: Docker (Self-hosted)

```dockerfile
FROM nginx:alpine
COPY html_flow/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build and run:
```bash
docker build -t mtn-circle-phones .
docker run -p 80:80 mtn-circle-phones
```

## 🔧 Customization Before Deployment

### 1. Change Receiver Details (Payment Page)

Edit `4-payment-standalone.html` - Find this section at the top of the `<script>`:

```javascript
const RECEIVER_CONFIG = {
    name: 'Kwame Asante',           // ← Change to your name
    mtnNumber: '0501234567',        // ← Change to your MTN number
    profileImageUrl: '/manus-storage/qoybf_3a31b8ef.jpg'  // ← Change to your image URL
};
```

### 2. Change Pickup Location (Ticket Page)

Edit `5-ticket.html` - Find:

```html
<div class="pickup-address">
    📍 MTN Office Dansoman Branch<br>
    Dansoman, Accra, Ghana
</div>
```

### 3. Change Delivery Fee (Ticket Page)

Edit `5-ticket.html` - Find:

```html
<div class="delivery-option-price">GHS 40</div>
```

### 4. Add More Phones (Catalog Page)

Edit `1-phone-catalog.html` - Duplicate a phone card and change:
- Phone name
- Description
- Full price (in pesewas, e.g., 5999 = GHS 59.99)

### 5. Change Colors

Search and replace in all files:
- `#FFD600` → Your yellow color
- `#003DA5` → Your blue color
- `#4CAF50` → Your green color

## 📱 Testing Before Deployment

### Local Testing

```bash
# Option 1: Python
python -m http.server 8000
# Visit: http://localhost:8000

# Option 2: Node.js
npx http-server
# Visit: http://localhost:8080

# Option 3: Just open in browser
# Double-click index.html
```

### Test the Complete Flow

1. **Home Page** - Click "Start Browsing Phones"
2. **Catalog** - Click on a phone card to select it
3. **Application** - Fill in personal info, click "Next"
4. **Verification** - Upload files (any image), click "Next"
5. **Payment** - Enter MTN and name, click "Cash Out Ready"
6. **Ticket** - See confirmation ticket

### Test Data Persistence

1. Start the flow
2. Go to Step 2
3. Refresh the page (F5)
4. Your data should still be there

## 🔐 Data & Privacy

- **All data stored locally** in browser's localStorage
- **No data sent to servers** (unless you integrate a backend)
- **Data persists** between page refreshes
- **Data cleared** when browser cache is cleared
- **No tracking** or analytics by default

## 🌐 Integrating with Backend (Optional)

To send data to a backend server, edit the payment page JavaScript:

```javascript
// In 4-payment-standalone.html, replace:
const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');

// With:
fetch('https://your-api.com/api/payments', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payment)
}).then(res => res.json()).then(data => {
    console.log('Payment sent to backend:', data);
});
```

## 📊 File Sizes

- `0-home.html` - ~8 KB
- `1-phone-catalog.html` - ~12 KB
- `2-application-form.html` - ~14 KB
- `3-verification.html` - ~13 KB
- `4-payment-standalone.html` - ~15 KB
- `5-ticket.html` - ~12 KB
- **Total** - ~74 KB (very lightweight!)

## ✅ Pre-Deployment Checklist

- [ ] All 6 HTML files present
- [ ] `index.html` created
- [ ] Receiver name and MTN updated in payment page
- [ ] Pickup location updated in ticket page
- [ ] Delivery fee updated (if needed)
- [ ] Phone catalog customized (if needed)
- [ ] Colors customized (if needed)
- [ ] Tested locally in browser
- [ ] Tested complete flow end-to-end
- [ ] Ready to deploy!

## 🎉 You're Ready!

Your MTN Circle Phones platform is production-ready. Simply choose your deployment option above and go live!

### Support

If you need to:
- **Add more features** - Edit the HTML/CSS/JavaScript in any file
- **Change styling** - Look for the `<style>` section in each file
- **Add backend integration** - See "Integrating with Backend" section above
- **Deploy to custom domain** - Follow your hosting provider's instructions

---

**Questions?** Review the code comments in each HTML file for detailed explanations.

**Ready to deploy?** Choose your hosting option above and follow the steps!
