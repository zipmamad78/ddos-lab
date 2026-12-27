# 🛡️ DDoS Simulation Lab

> شبیه‌ساز تعاملی حملۀ DDoS — **صرفاً آموزشی و کاملاً محلی**
> هیچ بسته‌ای به اینترنت ارسال نمی‌شود.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Eitaa](https://img.shields.io/badge/Eitaa-کانال-FF7E00?logo=telegram&logoColor=white)](https://eitaa.com/hackevaamniat)

---

## ⚠️ هشدار مهم

این پروژه **یک شبیه‌ساز آموزشی** است:

- ❌ هیچ ترافیک واقعی ارسال نمی‌کند
- ❌ هیچ اتصال شبکه‌ای برقرار نمی‌کند
- ❌ ابزار حمله نیست
- ✅ فقط برای **یادگیری مفاهیم دفاع سایبری** و **دموی آموزشی**

استفاده از ابزارهای واقعی برای حملۀ DDoS در ایران و اکثر کشورها **جرم** است. اگر قصد یادگیری جدی امنیت سایبری دارید، به پلتفرم‌های قانونی مانند TryHackMe، HackTheBox و CTFهای رسمی مراجعه کنید.

---

## ✨ چه چیزی یاد می‌گیری؟

- 📡 **ترافیک زنده** — بسته‌ها در لحظه به سمت سرور حرکت می‌کنند
- 💥 **۳ نوع حملۀ DDoS** — HTTP Flood، SYN Flood، UDP Amplification
- 🛡️ **۴ لایۀ دفاعی** — WAF، CDN، Auto-Scale، Blackhole
- 📊 **تله‌متری کامل** — RPS، بار سرور، تأخیر، پهنای باند، افت بسته
- 💰 **هزینۀ ماهانه** — دفاع چقدر آب می‌خورد
- 🎬 **۴ سناریوی آماده** — برای دموی سریع

---

## 🚀 اجرا

### روش ۱ — ساده‌ترین (بدون نصب)

1. فایل `index.html` را دانلود کن
2. روی آن **دابل‌کلیک** کن
3. در مرورگر (Chrome، Firefox، Edge، Safari) باز می‌شود ✅

**هیچ نصبی لازم نیست. هیچ سروری لازم نیست.**

### روش ۲ — سرور محلی (اختیاری)

**با Python 3:**
```bash
python3 -m http.server 8000