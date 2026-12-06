VEDANT EARTHMOVERS & TRANSPORT — Starter App

WHAT'S INCLUDED
- Responsive web app for Android phones, tablets, laptops and desktop browsers
- Invoice creation, editing, deleting, preview and browser Print / Save as PDF
- Customer register
- GST calculator (CGST + SGST split equally)
- Machine register
- Sales, GST, paid and outstanding summaries
- Offline app shell (installable PWA when hosted over HTTPS)
- Local browser storage and JSON backup export/import
- Your uploaded company logo and an invoice layout based on the uploaded sample

IMPORTANT LIMITATIONS
1. This version saves data locally in the browser/device. It does NOT yet automatically sync records between phone and computer.
2. To enable automatic online sync across devices, the app needs a shared cloud database and hosting setup. No login was requested; a public no-login cloud database is not safe for customer, GST and bank data. Before deployment, choose a secure owner-only access method or accept the data exposure risk.
3. The invoice is recreated to resemble your uploaded invoice, but is not a pixel-perfect copy. Verify all business, bank, PAN/GSTIN, customer and tax details before issuing invoices.
4. The sample invoice PDF showed invoice no. 28, date 30/11/2026, customer S. R. CONSTRUCTION, taxable amount ₹1,80,000, CGST 9%, SGST 9%, grand total ₹2,12,400. Those details are not inserted as a live invoice; only the business profile defaults are prefilled.
5. Host the folder on an HTTPS static host to install it as an app and use service-worker offline caching. Open index.html locally for a quick preview, but PWA install/offline caching requires HTTPS or localhost.

QUICK START
- Extract ZIP.
- Open index.html in Chrome for a quick local preview.
- For Android install and reliable offline app-shell support, publish this folder to an HTTPS host and choose Chrome > Install app / Add to Home screen.
- Export a JSON backup regularly. Import that same backup on another device to transfer the records manually.
