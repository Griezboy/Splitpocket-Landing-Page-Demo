# Subbi Digital — starter marketplace

A responsive HTML, CSS and vanilla JavaScript subscription marketplace concept.

## Included
- Responsive landing page with mobile navigation
- Search and category filters
- Sample subscription cards and detail modal
- Checkout form connected to a backend endpoint placeholder
- Example Node/Express Paystack initialize, verify and webhook routes

## Run the static front end
Open `index.html` in a browser. Browsing and filtering work locally. Checkout intentionally reports that it is not connected until the backend is configured.

## Run the example backend
Requires Node.js 18+.

```bash
npm init -y
npm install express dotenv
cp .env.example .env
# Add your Paystack TEST secret key to .env
node server.example.js
```

Then open http://localhost:3000. The server serves only the `public/` directory, keeping the example environment file and server source outside the static web root. The sample server stores orders in memory and is for development only. It is not production-ready.

## Before accepting real payments
1. Replace every demo listing, price, duration and description with verified information.
2. Confirm that each supplier permits your marketplace to sell the relevant plan or assign seats. Do not sell shared personal logins or passwords.
3. Use a persistent database, authenticated customer accounts, order ownership checks, rate limiting, validation and idempotent fulfilment.
4. Keep the Paystack secret key on the server only. Never put it in `app.js`, HTML or CSS.
5. Verify transaction status, amount, currency and reference server-side before activating any subscription. Process successful webhooks securely and only fulfil once.
6. Configure your real HTTPS domain, Paystack webhook URL, privacy policy, terms, refund policy and support contact.

## Paystack flow
The browser posts a `productId` and email to `/api/checkout/initialize`. The server looks up the trusted price and initializes the transaction with Paystack. The browser resumes the returned access code. Your server verifies the reference and checks successful status, amount and currency before fulfilling the order.

Official docs:
- https://paystack.com/docs/v2/payments/online/quickstart
- https://paystack.com/docs/payments/verify-payments/
