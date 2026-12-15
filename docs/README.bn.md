# paykit-bd

[![npm](https://img.shields.io/npm/v/paykit-bd)](https://www.npmjs.com/package/paykit-bd)
[![CI](https://github.com/joarder97/paykit-bd/actions/workflows/ci.yml/badge.svg)](https://github.com/joarder97/paykit-bd/actions/workflows/ci.yml)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](../package.json)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](../LICENSE)
[![good first issues](https://img.shields.io/github/issues/joarder97/paykit-bd/good%20first%20issue?label=good%20first%20issues&color=7057ff)](https://github.com/joarder97/paykit-bd/labels/good%20first%20issue)

[English](../README.md) · **বাংলা**

বাংলাদেশি payment gateway-গুলোর জন্য typed, zero-dependency payment client।
আজ আছে bKash tokenized checkout; provider seam-টা এমনভাবে তৈরি যে order
handling নতুন করে না লিখেই Nagad আর SSLCommerz পরে যোগ করা যাবে।

শুধু docs দেখে নয়, live bKash sandbox-এর সঙ্গে মিলিয়ে যাচাই করা হয়েছে —
docs সাত জায়গায় ভুল ছিল বা কিছুই বলেনি, সেগুলো
[bkash.md](bkash.md)-তে তালিকা করা আছে।

```bash
npm install paykit-bd
```

Node 20+ লাগবে। কোনো runtime dependency নেই — `fetch` আর `node:crypto`-ই যথেষ্ট।

## দ্রুত শুরু (Quickstart)

```ts
import { BkashClient, configFromEnv } from "paykit-bd/bkash";

const bkash = new BkashClient(configFromEnv());

// 1. Start the payment and send the customer to bKash.
const payment = await bkash.createPayment({ amount: "500", reference: "ORD-1042" });
redirect(payment.redirectUrl!);

// 2. When they come back, ask bKash what actually happened.
const settled = await bkash.executePayment(payment.paymentId);
if (settled.status === "completed") {
  await fulfilOrder("ORD-1042", settled.transactionId!);
}
```

bKash থেকে ফিরে আসা redirect-এ `status=success` থাকে, কিন্তু একা সেটার কোনো
মূল্য নেই — customer-এর browser ওই URL ধরে এসেছে, চাইলে সেটা বদলেও দিতে পারত।
আসল সিদ্ধান্ত দেয় `executePayment`।

## Webhook (IPN)

bKash payment notification পাঠায় Amazon SNS-এর মাধ্যমে, তাই যাচাই করতে হয়
**SNS message signature** — body-র HMAC নয়, যেটা বেশিরভাগ bKash integration
ধরে নেয়, তারপর বাদ দিয়ে দেয়।

```ts
// app/api/bkash/webhook/route.ts
import { createBkashWebhookHandler } from "paykit-bd/bkash/next";

export const POST = createBkashWebhookHandler(bkash, {
  onPaymentCompleted: async (event) => {
    await markPaid(event.reference!, event.transactionId!, event.amount!);
  },
});
```

Express-এর raw body লাগে, আর bKash পাঠায় `text/plain` হিসেবে, তাই
`express.json()` কিছুই দেখতে পায় না:

```ts
import { bkashWebhookMiddleware, rawBodyParser } from "paykit-bd/bkash/express";

app.post("/api/bkash/webhook", rawBodyParser(), bkashWebhookMiddleware(bkash, {
  onPaymentCompleted: fulfilOrder,
}));
```

`BKASH_WEBHOOK_TOPIC_ARN`-এ নিজের SNS topic বসান। না বসালে Amazon-signed যেকোনো
topic-ই পাস করে যাবে — অন্য কারো merchant account-এরটাও।

## হাতে বানানো client সাধারণত যা সামলায় না, এটা যা সামলায়

**Refresh-token-এর ফাঁদ।** এক ঘণ্টায় দুইবারের বেশি Refresh Token API call করলে
bKash আপনার merchant account পুরো এক ঘণ্টার জন্য block করে দেয়। এই budget
account-এর, আপনার process-এর নয় — তাই এটা rolling window-তে refresh গোনে,
budget শেষ হলে নতুন Grant নেয়, একই সময়ে আসা caller-দের একটাই acquisition-এ
মিলিয়ে দেয় (de-duplicate করে), আর retry loop-এর কারণে আপনার account block হওয়ার বদলে ঘণ্টায়
দশটা acquisition-এ local circuit breaker খুলে দেয়। token-টা shared store-এ
রাখলে একাধিক instance-এর মধ্যেও এটা ঠিক থাকে:

```ts
new BkashClient(config, { tokenStore: createKvTokenStore(redis) })
```

**জাল webhook।** SNS signature যাচাই হয় message-এর *ভেতরের* URL থেকে আনা
certificate দিয়ে। যে verifier ওই URL-কে Amazon host-এ pin করে না, সে
আক্রমণকারীর certificate এনে জাল "payment completed"-এর ওপর আক্রমণকারীর নিজের
signature-ই সত্য বলে মেনে নেবে — পরিষ্কার audit trail-সহ ফ্রি order।
কিছু fetch করার আগেই `SigningCertURL` যাচাই হয় `sns.<region>.amazonaws.com`-এর
বিরুদ্ধে।

**Refund-এ `sku` আর `reason` বাধ্যতামূলক।** docs পড়লে মনে হয় এগুলো optional।
যেকোনো একটা বাদ দিলে v2 refund API উত্তর দেয়
`{"message": "Invalid request body"}` — কোনো code নেই, field-এর নামও নেই।
তাই default মান সবসময় পাঠানো হয়।

**যে timestamp `Date` parse করতে পারে না।** bKash পাঠায়
`2026-09-18T06:00:19:952 GMT+0600` — millisecond-এর আগে একটা colon।
`new Date()` দেয় `Invalid Date`। আর refund API offset-টাই বাদ দিয়ে দেয়, আর
বোঝায় বাংলাদেশের সময়।

**চার রকম error envelope**, endpoint আর version অনুযায়ী আলাদা:
HTTP 200-সহ `{statusCode}` (200 মানেই success নয়), `{errorCode}`,
v2 refund API-তে `{internalCode, externalCode, errorMessageEn}`, আর bKash-এর
সামনে থাকা API Gateway থেকে `{message}`। চারটাই normalize হয়ে একটা
`BkashError` হয় — code-সহ, customer-এর কারণে হয়েছে কিনা, আর payment আগেই
settle হয়ে গেছে কিনা, সেসবসহ।

**টাকা integer-এ।** amount হিসাব হয় পয়সায়, কখনো float-এ নয়, তাই partial
refund যোগ করলে মূল amount-ই ফিরে আসে।

**Endpoint ভেদে বদলে যাওয়া field-এর নাম।** Create আর execute ফেরত দেয়
`merchantInvoiceNumber`; query ফেরত দেয় `merchantInvoice`। সব endpoint নেয়
`paymentID`, শুধু v2 refund API নেয় `paymentId`।

## Credentials ছাড়াই চেষ্টা করে দেখুন

```bash
pnpm smoke
```

bKash-এর প্রকাশিত demo credentials দিয়ে আসল bKash sandbox-এর বিরুদ্ধে চলে।
এটা token grant করে, refresh করে budget বদলাল কিনা দেখে, agreement আর payment
তৈরি করে, payment query করে, আগেভাগে execute করলে যে refuse করে তা নিশ্চিত
করে, error envelope-গুলো চালিয়ে দেখে, আর একটা URL ছাপে যেটা খুলে আপনি হাতে
payment শেষ করতে পারবেন। প্রতিটা push-এ CI-তেও এটা চলে।

## API

| | |
| --- | --- |
| `createPayment(input)` | Mode 0011, অথবা `extra.agreementID` দিয়ে 0001। |
| `executePayment(paymentId)` | চূড়ান্ত করুন। bKash যদি বলে এটা আগেই চলেছে, throw না করে আবার query করে। |
| `getPayment(paymentId)` | বর্তমান অবস্থা। বারবার ডাকা নিরাপদ — এটাই recovery path। |
| `refund(input)` | পুরো বা আংশিক। amount না দিলে `maxRefundableAmount` পড়ে নেয়। |
| `getRefunds({paymentId, transactionId})` | একটা transaction-এর বিরুদ্ধে নেওয়া সব refund। |
| `verifyWebhook(request)` | IPN message যাচাই করে normalize করে। |
| `createAgreement` / `executeAgreement` | PIN-only repeat payment-এর জন্য দুই ধাপের setup। |
| `getAgreement` / `cancelAgreement` | bKash-এর docs-এ নেই, sandbox-এ live আছে। |
| `tokenBudget()` | এই ঘণ্টায় কত refresh ব্যবহার হয়েছে। health endpoint-এ রাখার মতো। |

বিস্তারিত আর পুরো endpoint map: [bkash.md](bkash.md)।
নতুন gateway যোগ করা: [adding-a-provider.md](adding-a-provider.md)।

## অবস্থা (Status)

bKash tokenized checkout সম্পূর্ণ। Nagad আর SSLCommerz এখনো লেখা হয়নি —
`PaymentProvider` interface-টাই সেই seam যেখানে ওগুলো বসবে।

**Live sandbox-এর বিরুদ্ধে যাচাই করা:** grant token, refresh token, create
agreement (0000), create payment (0011, `sale` আর `authorization` দুটোই),
execute, query payment, agreement status আর cancel, v2-তে refund আর refund
status, আর চারটা error envelope-ই।

**End to end যাচাই করা হয়নি, কারণ test wallet-সহ একজন মানুষ লাগবে:** সম্পূর্ণ
হওয়া payment, ফলে agreement execute করা (0001), আর আসল টাকার refund। ওই
path-গুলো recorded response shape-এর বিরুদ্ধে unit test দিয়ে cover করা —
সেটা দুর্বলতর প্রমাণ — `pnpm smoke` একটা URL ছাপে, চাইলে হাতে payment শেষ করে
যাচাই করে দেখতে পারেন।

**একদমই যাচাই করা হয়নি:** আসল inbound IPN message, যার জন্য live merchant
account-এর বিরুদ্ধে listener URL register করতে bKash support লাগবে। SNS
verification test করা হয়েছে Amazon যেভাবে generate করে ঠিক সেভাবে আসল RSA key
দিয়ে generate করা signature-এর বিরুদ্ধে, কিন্তু bKash-এর নিজের কোনো message
এখনো এর ভেতর দিয়ে যায়নি। আপনি যদি একটা wire up করেন, verify হলো কিনা জানিয়ে
একটা issue দিলে কাজে লাগবে।

## অবদান রাখুন (Contributing)

paykit-bd-র উদ্দেশ্য হলো প্রত্যেক বাংলাদেশি developer যেন এটাই প্রথমে হাতে
নেয়, আর সেখানে পৌঁছাতে আরও হাত লাগবে:

- **Nagad আর SSLCommerz client।** seam তৈরি, আর
  [adding-a-provider.md](adding-a-provider.md) ধাপে ধাপে দেখিয়ে দেয়।
- **Field report।** আসল payment, refund বা IPN paykit-bd দিয়ে চালিয়ে থাকলে
  [জানান কাজ করেছে কিনা](https://github.com/joarder97/paykit-bd/issues/new?template=field_report.yml)।
- **Example আর docs**, বাংলাতেও।

শুরু করুন [good first issue](https://github.com/joarder97/paykit-bd/labels/good%20first%20issue)-গুলো
আর [CONTRIBUTING.md](../CONTRIBUTING.md) দিয়ে। প্রথমবার open source-এ অবদান
রাখছেন যাঁরা, তাঁদের খুব স্বাগতম।

paykit-bd যদি আপনার সময় বাঁচিয়ে থাকে, একটা star দিলে অন্য developer-দের
খুঁজে পেতে সুবিধা হবে।

## লাইসেন্স (License)

MIT
