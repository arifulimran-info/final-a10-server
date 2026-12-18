# CaterPro Server — Vercel + MongoDB Atlas (Free)

## ১. MongoDB Atlas (Free M0)
1. https://cloud.mongodb.com এ Free (M0) cluster বানান।
2. Database Access → একটি user + password বানান।
3. Network Access → `0.0.0.0/0` Allow করুন (Vercel এর IP fixed না)।
4. Connect → Drivers থেকে connection string কপি করুন (`mongodb+srv://...`)।

## ২. Vercel এ Deploy
1. এই ফোল্ডার GitHub এ push করুন (`.env` push করবেন না)।
2. Vercel → Add New Project → repo select করুন (Framework: Other)।
3. Settings → Environment Variables এ `.env.example` এর সব key বসান:
   - `MONGODB_URI` = Atlas string
   - `CLIENT_URL` = আপনার frontend URL (শেষে `/` ছাড়া)
   - `SERVER_URL` = এই API এর Vercel URL (যেমন https://my-api.vercel.app)
4. Deploy করুন। Test: `https://my-api.vercel.app/packages`

## ৩. Deploy এর পর
- Stripe/SSLCommerz এ callback URL হিসেবে `SERVER_URL` ব্যবহার হয় (`/sslc/success`, `/sslc/ipn`, `/sslc/fail`)।
- Frontend এর `API URL` কে Vercel URL এ বদলান।

## Local এ চালাতে
```
npm install
cp .env.example .env   # মান বসান
npm run dev
```
