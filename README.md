<p align="center"><img src="brand/nexlova-mark.png" alt="Nexlova" width="120"></p>

# موقع آدم — الوكيل الصوتي من Nexlova

هذا المستودع هو الموقع التسويقي لآدم (Adam)، موظف الذكاء الاصطناعي الصوتي من Nexlova. الموقع ثنائي اللغة (عربي/إنجليزي) وبيعرض آدم بصراحة: هو مين، بيعمل إيه، إزاي بيشتغل، لمين، والأسعار — مع تجربة حية من نفس الصفحة: دوس وتكلّم مع آدم بصوتك أو اكتبله، وهيرد عليك. آدم حاليًا بيخطّط للمهام بس ومش بينفّذها لوحده، والمكالمات الحقيقية لسه مش شغالة، والموقع بيقول ده بوضوح.

## المشكلة اللي بيحلها

الزائر اللي بيسمع عن آدم محتاج يفهم بسرعة هو بيعمل إيه بالظبط وحدوده إيه وسعره كام، ويجرّبه بنفسه قبل ما يكلّم حد. الموقع بيجاوب على ده كله في صفحة واحدة: شرح بسيط بالمصري والإنجليزية، تجربة صوتية وكتابية فورية، أسعار واضحة، وأسئلة شائعة — وبعدين زرار واتساب للتواصل المباشر.

## المميزات

- موقع ثابت ثنائي اللغة (عربي/إنجليزي) مع مبدّل لغة بيتحفظ اختيارك.
- تجربة حية لآدم من الصفحة الرئيسية: تكلّم بصوتك أو اكتب، وآدم يرد بصوته أو بنص (طلبات `/auth` و`/text` و`/voice` بتتمرر لـ Adam API على Railway عبر `vercel.json`).
- أقسام تعريفية: آدم هو مين، بيعمل إيه، إزاي بيشتغل، لمين (شركات، محلات، فريلانسرز).
- حدود معلنة بصراحة على الموقع: آدم بيخطّط للمهام بس ومش بينفّذها لوحده، والمكالمات الحقيقية لسه مش شغالة، وأي إجراء خارجي محتاج تأكيد صاحب الحساب.
- أسعار واضحة: اشتراك شهري 750 جنيه/شهر، أو شراء السورس كامل 2,500 جنيه كرخصة استخدام، والتكاليف الخارجية (الصوت والذكاء الاصطناعي) منفصلة.
- أسئلة شائعة وتواصل عبر واتساب: سيب رقمك والموقع يفتح واتساب برسالة جاهزة فيها رقمك وأنت اللي تبعتها.
- تتبّع تحويلات Meta (Meta CAPI) عبر `api/meta-capi.js` و`meta-track.js`.

---

# Adam Website — Nexlova's Voice AI Agent

This repository is the marketing website for Adam, the voice AI employee by Nexlova. The site is bilingual (Arabic/English) and presents Adam honestly: what he is, what he does, how he works, who he is for, and the pricing — with a live trial right on the page: tap and talk to Adam with your voice, or type to him, and he replies. Adam currently plans tasks only and does not execute them himself, and real phone calls are not yet available; the site states this clearly.

## Problem it solves

A visitor who hears about Adam needs to quickly understand exactly what he does, what his limits are, and what he costs — and to try him personally before talking to anyone. The site answers all of that on one page: a plain explanation in Egyptian Arabic and English, an instant voice and text trial, clear pricing, and an FAQ — then a WhatsApp button for direct contact.

## Features

- A static bilingual site (Arabic/English) with a language toggle that remembers your choice.
- A live Adam trial on the home page: talk with your voice or type, and Adam replies by voice or text (`/auth`, `/text`, and `/voice` requests are proxied to the Adam API on Railway via `vercel.json`).
- Explainer sections: what Adam is, what he does, how he works, and who he is for (companies, shops, freelancers).
- Honestly stated limits on the site: Adam plans tasks only and does not execute them himself, real phone calls are not yet available, and any external action needs the account owner's confirmation.
- Clear pricing: a 750 EGP/month subscription, or the full source for 2,500 EGP as a usage license, with external costs (voice and AI) separate.
- FAQ and WhatsApp contact: leave your number and the site opens WhatsApp with a ready message containing it, which you send yourself.
- Meta conversion tracking (Meta CAPI) via `api/meta-capi.js` and `meta-track.js`.

---

# Adam-WebSite

Static site for Adam (Nexlova voice agent). /auth, /text and /voice are proxied to the Adam API on Railway via vercel.json.
