# MTN Circle Phones - Complete Standalone HTML Flow

🎉 **Production-ready standalone HTML pages for the MTN Circle Phones iPhone Loan platform.**

All pages work together seamlessly with no backend required. Deploy to GitHub Pages, Netlify, Vercel, or any web hosting in minutes!

## 📁 Complete Flow (6 Pages)

### 0. **0-home.html** - Landing Page
- Professional hero section with animated icon
- 4 benefit feature cards
- "Start Browsing Phones" CTA button
- MTN yellow and blue branding

### 1. **1-phone-catalog.html** - Browse Phones
- Display all available phones (iPhone, Samsung, Budget)
- Show full price and half payment amounts
- Click any phone to start application
- MTN yellow and blue branding throughout

### 2. **2-application-form.html** - Personal Information
- Collect first name, last name, phone number
- Multi-step form with progress indicator
- Form validation
- Change phone option

### 3. **3-verification.html** - Identity Verification
- Upload selfie (face verification)
- Upload Ghana Card (ID verification)
- Drag & drop file upload support
- Image preview before submission
- File size validation (max 5MB)

### 4. **4-payment.html** - Payment & Cash Out
- Display receiver details (admin configured)
- Collect sender MTN and full name
- Show payment summary
- "Cash Out Ready" button with loading state
- Loading message: "Please kindly wait while our customer receives money"

### 5. **5-ticket.html** - Confirmation Ticket
- Display loan confirmation ticket
- Show all loan details
- Pickup instructions (MTN Office Dansoman Branch)
- Delivery booking option (GHS 40 fee)
- Print ticket functionality
- Important notes and instructions

## 🚀 Quick Start

### Option 1: Local Testing
1. Open `1-phone-catalog.html` in your browser
2. Click through each step to test the complete flow
3. All data is stored in browser session storage

### Option 2: Deploy to GitHub Pages (Recommended)
```bash
# 1. Create new repository at github.com/new
# 2. Clone it
git clone https://github.com/YOUR-USERNAME/mtn-circle-phones.git
cd mtn-circle-phones

# 3. Copy all HTML files
cp html_flow/* .

# 4. Commit and push
git add . && git commit -m "Add MTN Circle Phones" && git push

# 5. Enable Pages in Settings → Deploy from main branch
# Your site: https://YOUR-USERNAME.github.io/mtn-circle-phones/
```

### Option 3: Deploy to Web Hosting
1. Upload all HTML files to your web hosting
2. Ensure files are in the same directory
3. Access the first page: `1-phone-catalog.html`

### Option 4: Deploy to Netlify
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --dir=html_flow
```

### Option 5: Deploy to Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

## 📋 Features

### ✅ Complete User Flow
- Phone selection → Application → Verification → Payment → Ticket
- Progress indicator showing current step
- Back buttons to navigate between steps
- Session storage to persist data across pages

### ✅ Form Validation
- Real-time validation with error messages
- Phone number format validation (10 digits)
- Name validation (minimum 2 characters)
- File upload validation (size, type)

### ✅ File Upload
- Drag and drop support
- Image preview
- File size validation (max 5MB)
- Remove and re-upload functionality

### ✅ Payment Flow
- Display receiver details (admin configured)
- Collect sender information
- Payment summary with pricing
- Loading state with exact message
- 3-second simulation before proceeding to ticket

### ✅ Ticket Generation
- Unique ticket ID generation
- Complete loan details
- Pickup instructions with location
- Delivery booking option
- Print functionality
- Important notes

### ✅ Responsive Design
- Mobile-friendly layout
- Tablet optimization
- Desktop display
- Works on all screen sizes

### ✅ MTN Branding
- Yellow (#FFD600) and Blue (#003DA5) colors
- Consistent header and footer
- Professional styling
- Brand consistency across all pages

## 🔧 Customization

### Change Receiver Details (Payment Page)
Edit `4-payment.html` and update:
```html
<div class="receiver-name">Kwame Asante</div>
<div class="receiver-mtn">0501234567</div>
<div class="receiver-avatar">KA</div>
```

### Change Pickup Location (Ticket Page)
Edit `5-ticket.html` and update:
```html
<div class="pickup-address">
    📍 MTN Office Dansoman Branch<br>
    Dansoman, Accra, Ghana
</div>
```

### Change Delivery Fee (Ticket Page)
Edit `5-ticket.html` and update:
```html
<div class="delivery-option-price">GHS 40</div>
```

### Change Phone Catalog (Catalog Page)
Edit `1-phone-catalog.html` and add/remove phone cards:
```html
<div class="phone-card" onclick="goToApplication('Phone Name', price)">
    <!-- Phone card content -->
</div>
```

### Change Colors
Edit the CSS in each file:
- Yellow: `#FFD600` → your color
- Blue: `#003DA5` → your color
- Green: `#4CAF50` → your color

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔐 Security Notes

- All data is stored in browser session storage (cleared when browser closes)
- No data is sent to external servers in these HTML files
- For production, integrate with backend API
- Add HTTPS when deploying to production
- Validate all user input on backend

## 📊 Complete Data Flow

```
index.html (redirects to home)
    ↓
0-home.html (Landing Page)
    ↓ [Start Browsing Phones]
1-phone-catalog.html (Browse Phones)
    ↓ [Click Phone Card]
2-application-form.html (Personal Info)
    ↓ [Fill & Next]
3-verification.html (Face & Ghana Card)
    ↓ [Upload & Next]
4-payment-standalone.html (Payment)
    ↓ [Cash Out Ready]
5-ticket.html (Confirmation)
    ↓ [Done!]
```

## 🔗 Integration with Backend

To integrate with your backend API:

### In `2-application-form.html`:
```javascript
// Replace this:
sessionStorage.setItem('applicationData', JSON.stringify(formData));

// With this:
fetch('/api/loans/createApplication', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
}).then(res => res.json()).then(data => {
    sessionStorage.setItem('applicationId', data.id);
    window.location.href = '3-verification.html';
});
```

### In `3-verification.html`:
```javascript
// Upload files to backend
const formData = new FormData();
formData.append('selfie', document.getElementById('selfieInput').files[0]);
formData.append('card', document.getElementById('cardInput').files[0]);

fetch('/api/loans/uploadDocuments', {
    method: 'POST',
    body: formData
}).then(res => res.json()).then(data => {
    sessionStorage.setItem('verificationData', JSON.stringify(data));
    window.location.href = '4-payment.html';
});
```

### In `4-payment.html`:
```javascript
// Submit payment and trigger Telegram notification
fetch('/api/loans/initiatePayment', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(paymentData)
}).then(res => res.json()).then(data => {
    // Poll for approval status
    const checkStatus = setInterval(() => {
        fetch(`/api/loans/getPaymentStatus/${data.paymentId}`)
            .then(res => res.json())
            .then(status => {
                if (status.approved) {
                    clearInterval(checkStatus);
                    window.location.href = '5-ticket.html';
                }
            });
    }, 2000);
});
```

## 📞 Support

For issues or questions:
1. Check browser console for errors (F12)
2. Verify all files are in the same directory
3. Clear browser cache if pages don't update
4. Test in different browsers
5. Check file permissions if deployed to server

## 📄 License

These HTML files are part of the MTN Circle Phones platform. Use and modify as needed for your business.

## 🎉 Ready to Deploy!

Your MTN Circle Phones HTML flow is ready to deploy anywhere:
- ✅ No backend required for testing
- ✅ Works on any web hosting
- ✅ Mobile responsive
- ✅ Professional MTN branding
- ✅ Complete user flow

Choose your deployment option above and get started!

---

**Questions?** Review the code comments in each HTML file or refer to the main project documentation.
