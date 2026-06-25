# MTN Circle Phones - GitHub Deployment Guide

Complete standalone HTML flow ready for GitHub Pages deployment. No backend server required!

## 📁 Files Included

### User Flow Pages (5 pages)
1. **1-phone-catalog.html** - Browse and select phones
2. **2-application-form.html** - Enter personal information
3. **3-verification.html** - Upload selfie and Ghana Card
4. **4-payment-standalone.html** - Payment with admin approval
5. **5-ticket.html** - Confirmation ticket with pickup/delivery

### Admin Panel
- **admin-panel.html** - Approve/decline payments and view history

### Documentation
- **README.md** - Quick reference guide
- **GITHUB_DEPLOYMENT.md** - This file

## 🚀 Quick Start - Deploy to GitHub Pages

### Step 1: Create GitHub Repository

```bash
# Create new repository on GitHub
# Name: mtn-circle-phones
# Description: MTN Circle Phones iPhone Loan Platform
```

### Step 2: Clone and Add Files

```bash
# Clone your repository
git clone https://github.com/YOUR-USERNAME/mtn-circle-phones.git
cd mtn-circle-phones

# Copy all HTML files to root
cp html_flow/* .

# Commit and push
git add .
git commit -m "Add MTN Circle Phones HTML flow"
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository settings
2. Scroll to "GitHub Pages" section
3. Select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"

### Step 4: Access Your Site

Your site will be live at:
```
https://YOUR-USERNAME.github.io/mtn-circle-phones/1-phone-catalog.html
```

## 📋 File Structure

```
mtn-circle-phones/
├── 1-phone-catalog.html
├── 2-application-form.html
├── 3-verification.html
├── 4-payment-standalone.html
├── 5-ticket.html
├── admin-panel.html
├── README.md
└── GITHUB_DEPLOYMENT.md
```

## 🎯 How It Works

### User Flow
1. **Phone Catalog** - User selects a phone
2. **Application Form** - Enters personal info
3. **Verification** - Uploads selfie and Ghana Card
4. **Payment** - Enters MTN number and name, clicks "Cash Out Ready"
5. **Ticket** - Receives confirmation ticket

### Admin Approval
1. Open **admin-panel.html**
2. View pending payments
3. Click "Approve" or "Decline"
4. User automatically sees the result

### Data Storage
- All data stored in browser's localStorage
- No backend server required
- Data persists between page refreshes
- Open admin panel in separate browser tab to approve payments

## 🔧 Customization

### Change Receiver Details (Payment Page)

Edit `4-payment-standalone.html` and find:
```html
<div class="receiver-name" id="receiverName">Kwame Asante</div>
<div class="receiver-mtn" id="receiverMTN">0501234567</div>
<div class="receiver-avatar" id="receiverAvatar">KA</div>
```

Change to your details:
```html
<div class="receiver-name" id="receiverName">Your Name</div>
<div class="receiver-mtn" id="receiverMTN">0501234567</div>
<div class="receiver-avatar" id="receiverAvatar">YN</div>
```

### Change Pickup Location (Ticket Page)

Edit `5-ticket.html` and find:
```html
<div class="pickup-address">
    📍 MTN Office Dansoman Branch<br>
    Dansoman, Accra, Ghana
</div>
```

### Change Delivery Fee (Ticket Page)

Edit `5-ticket.html` and find:
```html
<div class="delivery-option-price">GHS 40</div>
```

### Change Colors

Edit the CSS in each file:
- Yellow: `#FFD600` → your color
- Blue: `#003DA5` → your color
- Green: `#4CAF50` → your color

### Add More Phones (Catalog Page)

Edit `1-phone-catalog.html` and duplicate a phone card:
```html
<div class="phone-card" onclick="goToApplication('Phone Name', 5999)">
    <div class="phone-image">📱</div>
    <div class="phone-name">Phone Name</div>
    <div class="phone-desc">Phone Description</div>
    <div class="phone-price">
        <div>Full Price</div>
        <div class="price-amount">GHS 5,999.00</div>
    </div>
    <div class="phone-half">
        <div>Half Payment (Cash Out)</div>
        <div class="price-amount">GHS 2,999.50</div>
    </div>
    <button class="apply-btn">Apply for Loan</button>
</div>
```

## 📱 Testing Locally

### Option 1: Open in Browser
Simply open `1-phone-catalog.html` in your browser and test the flow.

### Option 2: Local Server
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Then visit: http://localhost:8000/1-phone-catalog.html
```

## 🧪 Testing the Payment Flow

1. **Open in Two Tabs**
   - Tab 1: Open `1-phone-catalog.html` and go through the flow
   - Tab 2: Open `admin-panel.html` to approve payments

2. **Test Payment**
   - In Tab 1, reach the payment page
   - Enter sender MTN and name
   - Click "Cash Out Ready"
   - In Tab 2, you'll see a pending payment
   - Click "Approve" in the admin panel
   - In Tab 1, you'll see the success message and proceed to ticket

3. **Check Data**
   - Open browser DevTools (F12)
   - Go to Application → Local Storage
   - View stored data for each page

## 🔐 Security Notes

- All data stored in browser localStorage (not encrypted)
- No data sent to external servers
- For production, integrate with backend API
- Add authentication for admin panel
- Use HTTPS when deployed

## 🌐 Alternative Deployment Options

### Option 1: Netlify
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --dir=.
```

### Option 2: Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel
```

### Option 3: Traditional Web Hosting
1. Upload all HTML files to your web hosting
2. Ensure files are in the same directory
3. Access `1-phone-catalog.html`

### Option 4: Docker
```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 📊 Data Flow

```
1-phone-catalog.html
    ↓ (stores selectedPhone in sessionStorage)
2-application-form.html
    ↓ (stores applicationData in sessionStorage)
3-verification.html
    ↓ (stores verificationData in sessionStorage)
4-payment-standalone.html
    ↓ (stores paymentData in localStorage as pending)
admin-panel.html (separate tab)
    ↓ (approves/declines payment)
5-ticket.html
    ↓ (displays confirmation)
```

## 🔗 Integration with Real Backend

To integrate with a real backend API:

### In `4-payment-standalone.html`, replace:
```javascript
// Replace this:
const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');
pendingPayments.push(payment);
localStorage.setItem('pendingPayments', JSON.stringify(pendingPayments));

// With this:
fetch('https://your-api.com/api/loans/initiatePayment', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payment)
}).then(res => res.json()).then(data => {
    sessionStorage.setItem('paymentId', data.paymentId);
    checkPaymentStatus();
});
```

### In `admin-panel.html`, replace:
```javascript
// Replace this:
const pendingPayments = JSON.parse(localStorage.getItem('pendingPayments') || '[]');

// With this:
fetch('https://your-api.com/api/loans/getPendingPayments')
    .then(res => res.json())
    .then(data => {
        pendingPayments = data;
        loadPendingPayments();
    });
```

## 📞 Support & Troubleshooting

### Issue: Pages not loading after deployment
- Check that all files are in the same directory
- Verify file names match exactly (case-sensitive)
- Clear browser cache (Ctrl+Shift+Delete)

### Issue: Data not persisting
- Check browser localStorage is enabled
- Open DevTools → Application → Local Storage
- Verify data is being stored

### Issue: Admin panel not showing pending payments
- Make sure both tabs are on the same domain
- Check browser localStorage permissions
- Try opening admin panel in a new tab

### Issue: Links not working
- Verify all HTML files are in the root directory
- Check file names in links match actual files
- Use relative paths (not absolute)

## 🎉 You're Ready!

Your MTN Circle Phones platform is ready to deploy. Simply push to GitHub and share the link with users!

### Quick Checklist
- ✅ All 5 HTML files created
- ✅ Admin panel created
- ✅ Data storage working (localStorage)
- ✅ Payment flow functional
- ✅ Responsive design
- ✅ MTN branding applied
- ✅ Ready for GitHub Pages

## 📝 Next Steps

1. **Customize** - Update receiver details, colors, and phone catalog
2. **Deploy** - Push to GitHub and enable Pages
3. **Test** - Go through the complete flow
4. **Share** - Share the GitHub Pages URL with users
5. **Monitor** - Check admin panel for pending payments

---

**Questions?** Review the code comments in each HTML file or refer to the README.md for more details.
