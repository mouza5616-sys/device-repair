# Device Repair by Photo — صيانة الأجهزة بالصور

An Arabic, right-to-left web app that helps users document a device fault with a photo, describe the symptoms, and get an indicative diagnosis with safe inspection steps, safety warnings, and clear signs for when to visit a technician.

تطبيق ويب عربي (RTL) يساعد المستخدم يوثّق عطل الجهاز بصورة، يوصف الأعراض، ويحصل على تشخيص إرشادي وخطوات فحص آمنة وتحذيرات سلامة وعلامات واضحة لامتى يروح لفني.

## Features / المميزات

- Device types: phone, laptop, home appliance, electronics — موبايل، لاب توب، جهاز منزلي، إلكترونيات
- Photo upload/camera capture with a fault pin — رفع أو تصوير صورة العطل وتعليم مكانه بدبوس
- Client-side photo analysis (no uploads, no API keys): color, brightness and texture/edge statistics of the pinned region suggest crack-like texture, dark/black screen, rust/scorch tint, or moisture oxidation, combined with symptoms to rank the indicative diagnosis — تحليل صورة داخل المتصفح من غير رفع أو مفاتيح API: ألوان وإضاءة وملمس منطقة العطل ترجّح كسرًا أو شاشة سوداء أو صدأ/حرق أو أكسدة رطوبة، وتندمج مع الأعراض لترتيب التشخيص الإرشادي
- 4 ready examples and a 15-fault knowledge base — 4 أمثلة جاهزة وقاعدة 15 عطلًا شائعًا
- Urgency level, likely causes, safe checks, and safety warnings — درجة الاستعجال والأسباب وخطوات الفحص والتحذيرات
- Copy a summary for a technician and download a report — نسخ ملخص للفني وتنزيل تقرير

## Disclaimer / تنبيه

The diagnosis is indicative, based on the user's description, symptoms, and simple in-browser photo heuristics (lighting and shadows can mislead it). It is **not** a replacement for a qualified technician and cannot confirm a fault. If there is smoke, a burning smell, or a swollen battery, disconnect the device immediately and visit a technician.

التشخيص إرشادي ومبني على وصف المستخدم والأعراض وتحليل بسيط للصورة داخل المتصفح (الإضاءة والظل ممكن يضللوه)، و**مش بديل** عن فني متخصص ومش بيأكد العطل. لو في دخان أو ريحة حرق أو بطارية منتفخة، افصل الجهاز فورًا وروح لفني.

## Run / التشغيل

Open `index.html` in any browser. No build step or dependencies.

افتح `index.html` في أي متصفح، من غير أي إعدادات أو مكتبات.

Built by Moaz Mohamed — HTML, CSS, JavaScript, RTL Arabic.
