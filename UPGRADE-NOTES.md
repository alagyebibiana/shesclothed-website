# She'sCLOTHED.NG — Developer Upgrade Notes

This website is a fully functional frontend prototype. Below are the integration points to wire in before going live.

---

## 1. WhatsApp Number
Replace all instances of `234XXXXXXXXXX` with the actual WhatsApp Business number.
Files to update: index.html, catalog.html, product.html, cart.html, checkout.html, custom.html, faq.html

---

## 2. Payment Gateway
The checkout form is a UI prototype. To accept real payments:

**Recommended: Paystack (Nigerian market)**
```html
<script src="https://js.paystack.co/v1/inline.js"></script>
```
Replace the `placeOrder()` function in checkout.html:
```javascript
function placeOrder(e) {
  e.preventDefault();
  const handler = PaystackPop.setup({
    key: 'pk_live_YOUR_PAYSTACK_PUBLIC_KEY',
    email: document.querySelector('input[type=email]').value,
    amount: grandTotal * 100, // kobo
    currency: 'NGN',
    ref: 'SC_' + Date.now(),
    callback: function(response) {
      saveCart([]);
      document.getElementById('success-overlay').classList.add('show');
    },
    onClose: function() { showToast('Payment window closed'); }
  });
  handler.openIframe();
}
```
See: references/payment-integrations.md

---

## 3. Product Images
Replace placeholder divs in catalog.html, product.html, and index.html:
- Add actual product images to assets/ folder
- Replace `<div style="background:var(--blush)...">` with `<img src="assets/[filename].jpg" alt="[Product Name]">`

---

## 4. Brand Assets
- Replace `nav-logo` text with `<img src="assets/logo.svg" alt="She'sCLOTHED.NG">`
- Update CSS variables in global.css with actual brand hex codes once received
- Add actual font files if custom fonts are provided

---

## 5. Instagram Integration
Replace static `.insta-item` placeholders in index.html with the Instagram Basic Display API or a service like LightWidget.

---

## 6. Email / Newsletter
Connect the newsletter form to Mailchimp, Brevo, or ConvertKit:
- Use their embed code OR replace `handleNewsletterSignup()` with a fetch() POST to their API

---

## 7. Backend / Order Management
For production, consider adding:
- Firebase Firestore (simple, no-server option) for storing orders
- Node.js + Express + MongoDB for full control
- Shopify Hydrogen if client wants a managed platform

---

## 8. Delivery Tracking
- Integrate GIG Logistics, Sendbox, or Kwik Delivery API for live tracking
- Add a "Track My Order" page with a tracking number input

---

## 9. New Arrivals Page
new-arrivals.html — filter PRODUCTS array by `tag: 'New Arrival'` and render the same product grid. Copy catalog.html structure.

---

## 10. About & Delivery Pages
about.html — Brand story, founder message, brand photos (pending assets)
delivery.html — Delivery zones, timelines, return policy (pending from client)
