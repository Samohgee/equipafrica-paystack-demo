EQUIPAFRICA PAYSTACK CHECKOUT DEMO

Architecture: static HTML/CSS/JS storefront + Vercel serverless Node.js API routes.

PAYMENT SAFETY: Use ONLY a Paystack TEST secret key beginning sk_test_. Never place a secret key in frontend code, GitHub, or chat. Never use the live secret key for this demo.

DEPLOYMENT:
1. Extract this ZIP.
2. Create a PRIVATE GitHub repository and upload the contents of this folder to its root (index.html must be at root).
3. Import that repository into Vercel.
4. In Vercel Project Settings > Environment Variables, create PAYSTACK_SECRET_KEY and paste your Paystack TEST secret key. Select Preview and Production environments.
5. Redeploy after saving the variable.
6. Open the HTTPS deployment URL and test checkout using Paystack test-card details from the official Paystack documentation/dashboard.

LOCAL TEST: Vercel API routes do not run by double-clicking index.html. Install Vercel CLI and run `vercel dev`; use a local .env.local file containing PAYSTACK_SECRET_KEY=sk_test_... and never commit it.

LIMITATIONS: Sample products/prices and images; no persistent order database, stock deduction, admin backend, or webhook/order reconciliation. Payment callback verifies status server-side. Before production, implement persistent orders, webhook signature verification, idempotency, stock controls, real product data, correct contact details and approved live payment configuration.

Designed by SAMSEC LABS — test-payment demonstration only.
