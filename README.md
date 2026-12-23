# BM College Fun Hub

বরিশাল সরকারি ব্রজমোহন কলেজের শিক্ষার্থীদের জন্য একটাই মজার গেম: “নতুন বছরে বিএম কলেজে তোমার ভাগ্য ২০২৭”।
One simple fun game for students of Government Brojomohun (BM) College, Barisal: their 2027 campus fortune.
এটি শিক্ষার্থীদের বানানো অনানুষ্ঠানিক ফান পেজ, কলেজের অফিসিয়াল ওয়েবসাইট নয়।
This is an unofficial student fun page, not the college's official website.

## লাইভ ঠিকানা / Live address

লাইভ ঠিকানা: https://bm-college-fun-hub.onrender.com

## নিজের কম্পিউটারে চালানো / Run locally

```bash
npm install
npm start
```

তারপর ব্রাউজারে খুলুন: http://localhost:3000

কোনো dependency নেই, শুধু Node.js 18+ লাগবে। সাইটের পুরো পেজ একটাই ফাইলে:
`public/index.html` (ছবিসহ সব inline)। শেয়ার কার্ডের QR ও Facebook preview-এর
জন্য `og-preview.js`-এ embedded ছবি server থেকে `/assets/og-preview.png` হিসেবে যায়।

## Render-এ ফ্রি লাইভ করা / Deploy free on Render

1. এই কোড GitHub repo-তে রাখুন (বর্তমান repo: `abdullahff46629-boop/bm-college-fun-hub-Public`)।
2. Render (render.com)-এ login করে **New → Web Service** বেছে নিন।
3. GitHub repo `bm-college-fun-hub-Public` সিলেক্ট করুন।
4. সেটিংস: Name `bm-college-fun-hub`, Runtime **Node**,
   Build Command `npm install`, Start Command `npm start`, Plan **Free**।
   (`render.yaml` থাকায় বেশিরভাগ সেটিং নিজে থেকে বসে যাবে।)
5. **Create Web Service** চাপুন। কয়েক মিনিটে সাইট লাইভ হবে।
6. লাইভ ঠিকানা মিলিয়ে দেখুন। ঠিকানা `bm-college-fun-hub.onrender.com`
   না হলে `public/index.html`-এর তিন জায়গায় (`SITE_URL`, `og:url`,
   `og:image`) আসল ঠিকানা বসিয়ে আবার push করুন, Render নিজে থেকে
   নতুন version লাইভ করে দেবে।

মনে রাখুন: Render-এর ফ্রি plan-এ সাইট কিছুক্ষণ ব্যবহার না হলে ঘুমিয়ে যায়,
প্রথমবার খুলতে আনুমানিক ৫০ সেকেন্ড থেকে ১ মিনিট লাগতে পারে।
Note: on Render's free plan the site sleeps when idle; the first visit
after a while can take roughly 50 seconds to 1 minute to load.
