SINGLE-CLICK WORKING SITE FILES (FIXED ADMIN)

FILES:
- index.html
- admin.html (fixed: shows orders without needing Firestore composite index)
- download.html
- firestore_rules.txt

IMPORTANT FOR TESTING:
If admin shows Firestore error "Missing or insufficient permissions", then in Firestore Rules allow read/write temporarily for testing.

FLOW:
1) Buyer: index.html -> submit -> creates an order
2) Admin: admin.html -> see pending order -> paste link -> Approve
3) Buyer: download.html?order=... -> download (expires + one-time)


IMPORTANT:
- Buyers cannot open http://localhost... links. Upload to GitHub Pages/Firebase Hosting so the link becomes your real website URL automatically.


AUTO EMAIL DELIVERY (EmailJS):
1) Create EmailJS:
   - Add Email Service (Gmail/Outlook or other)
   - Create Email Template
2) In admin.html search and paste:
   EMAILJS_PUBLIC_KEY / EMAILJS_SERVICE_ID / EMAILJS_TEMPLATE_ID
3) In EmailJS template use variables:
   {{to_email}} {{order_id}} {{service_name}} {{amount}} {{expiry}} {{download_url}}
4) Now: Admin clicks Approve -> WhatsApp draft opens + Email sends automatically.


EMAILJS: Keys already configured (service_4c5cywy / template_4xqhlme).
Auto email will work after hosting.


WHATSAPP FIX:
- Buyer can enter 10-digit number; admin auto adds +91.
EMAILJS TEMPLATE VARIABLES:
- to_email, order_id, service_name, amount, expiry, download_url


ADMIN FIX:
- Admin now loads all orders with orderBy(createdAt) and filters pending locally.
- This avoids Firestore composite index errors.
