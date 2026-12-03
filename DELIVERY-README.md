# Secure PDF delivery – Merveyra Digital

The website never links to the PDF. Keep the original file outside the web folder.

## Current flow (v1, WhatsApp only)
1. Customer taps any Order button -> WhatsApp opens to +91 93909 70643 with the prefilled message.
2. You confirm the payment yourself.
3. You send the PDF personally in the chat. Do not upload it to this site.

## Planned flow with Razorpay
1. Server creates a Razorpay Order (amount 15000 paise, currency INR). Never create it in browser code.
2. Browser opens Razorpay Checkout using the order id. Mount the button in `#checkout-slot` in `index.html`.
3. Razorpay calls your server webhook (`payment.captured`). Verify the `X-Razorpay-Signature` header with your webhook secret before trusting it.
4. Server stores the paid order, then generates a private download link:
   - PDF sits in private storage (S3, Cloudflare R2 or Google Cloud Storage), not public.
   - Link is a signed URL that expires in 15–60 minutes and works for a limited number of downloads.
5. Send the link by WhatsApp or email. Optional: add the buyer's phone number as a watermark on the PDF.

## Rules
- No public URL to the PDF anywhere in the site, HTML, images folder or sitemap.
- Never put Razorpay key secret or webhook secret in front-end code.
- Test with Razorpay test mode before going live.
