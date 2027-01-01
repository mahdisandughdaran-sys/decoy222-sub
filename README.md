# Decoy222 subscription

این ریپو یک کپی از ساب اصلی است. فایل `output.txt` در
[my-config-updatertttt](https://github.com/mahdisandughdaran-sys/my-config-updatertttt)
هیچ‌وقت از اینجا نوشته نمی‌شود.

لینک ساب Decoy222:

```
https://raw.githubusercontent.com/mahdisandughdaran-sys/decoy222-sub/main/decoy222.txt
```

`convert.py` ساب اصلی را می‌خواند. روی `vless` و `trojan` پارامتر
`dialMode=Decoy222.auto.chatgpt.com` اضافه می‌شود و داخل JSON کانفیگ‌های
`vmess` فیلد `dialMode` گذاشته می‌شود. `ss` و `wireguard` و `hysteria` و
`tuic` دست نخورده می‌مانند، چون Decoy222 فقط روی TCP که اولش TLS است کار می‌کند.

این لینک را در PattNG یا PattN بگذار. v2rayNG معمولی این پارامتر را نمی‌فهمد.

برای تازه‌سازی خودکار، فایل `ci/update.yml` را به
`.github/workflows/update.yml` منتقل کن. توکنی که این ریپو را ساخت مجوز
`workflow` نداشت، برای همین خودِ اکشن هنوز فعال نشده است.
