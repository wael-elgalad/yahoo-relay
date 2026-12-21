# Yahoo Finance Relay — TRADEMASTER PRO

Cloudflare Worker بسيط يشتغل وسيط (relay) بين تطبيق TRADEMASTER PRO و Yahoo Finance، لأن Yahoo لا يسمح بالاتصال المباشر من المتصفح (مشكلة CORS).

**الرابط الحالي:** https://yahoo-relay.waeldev.workers.dev

## طريقة الاستخدام

الوسيط يقبل طلب واحد فقط:

```
GET /?q=<رابط Yahoo مشفّر بالكامل>
```

مثال — فريم M1 لمدة يوم واحد لسهم AAPL:

```
https://yahoo-relay.waeldev.workers.dev/?q=https%3A%2F%2Fquery1.finance.yahoo.com%2Fv8%2Ffinance%2Fchart%2FAAPL%3Finterval%3D1m%26range%3D1d
```

### القواعد

- الهدف مسموح فقط لو يبدأ بـ `https://query1.finance.yahoo.com/` أو `https://query2.finance.yahoo.com/` — أي شيء آخر يرجع **403**.
- لازم `encodeURIComponent` على رابط Yahoo **كامل**، وإلا `interval` و `range` بيضيعوا وهتظهر فريمات غلط:

  ```js
  const relayUrl = `https://yahoo-relay.waeldev.workers.dev/?q=${encodeURIComponent(yahooUrl)}`;
  ```

- الكاش في الذاكرة: 30 ثانية لكل رابط، والرد عليه بيجي معاه هيدر `x-relay-cache: hit` أو `miss`.
- CORS مفتوح (`*`) مع دعم `OPTIONS`.

## الملفات

| الملف | الوظيفة |
|---|---|
| `src/index.js` | كود الـ Worker نفسه |
| `wrangler.toml` | إعدادات Wrangler — اسم الـ Worker: `yahoo-relay` |
| `package.json` | سكربتات التشغيل المحلي والنشر |

## ربط GitHub بـ Cloudflare (نشر تلقائي عند كل Push)

1. Cloudflare Dashboard → **Workers & Pages** → اختار `yahoo-relay`.
2. من **Settings → Build** (أو **Deployments**) → **Connect to Git**.
3. اختار **GitHub** → اسمح لـ Cloudflare GitHub App بالوصول لمستودع `wael-elgalad/yahoo-relay`.
4. تأكد من الإعدادات:
   - Branch: `main`
   - Deploy command: `npx wrangler deploy`
   - اسم الـ Worker في `wrangler.toml` هو `yahoo-relay` (نفس اسم الـ Worker الحالي → نفس الرابط من غير أي تغيير في التطبيق).
5. اضغط Connect. من الآن أي `push` على `main` هيتنشر تلقائيًا على Cloudflare.

> حالة الربط: **متفعّل** — Production branch: `main`، Deploy command: `npx wrangler deploy`، Root directory: `/`. أي push جديد على `main` بينشر تلقائيًا على `yahoo-relay.waeldev.workers.dev`.

## تشغيل محلي

```bash
npm install
npx wrangler dev
```

## فحص سريع

```bash
curl "https://yahoo-relay.waeldev.workers.dev/?q=https%3A%2F%2Fquery1.finance.yahoo.com%2Fv8%2Ffinance%2Fchart%2FAAPL%3Finterval%3D1m%26range%3D1d"
```

لو الرد فيه `"chart":{"result":[...` يبقى الوسيط شغال تمام.
