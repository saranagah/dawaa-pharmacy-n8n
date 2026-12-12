# Dawaa Pharmacy · صيدلية دواء

## English

**Dawaa Pharmacy** is an AI pharmacy assistant built with n8n. Customers send a message or a prescription photo on WhatsApp. The AI reads the request, matches each medicine against the catalog in Google Sheets, and reserves the stock. If an item is out of stock, the bot suggests alternatives with the same active ingredient and strength. Controlled medicines, and any request the AI is unsure about, always go to the pharmacist, who approves or rejects with one tap on Telegram.

The system also expires old reservations automatically, posts a daily low-stock reorder list, and logs every workflow error.

**Dawaa Pulse** is the monitoring dashboard (index.html): stock vs. reorder level, reservation statuses, and the error log. Customer names are masked and phone numbers are never shown.

**Built with:** n8n, WhatsApp Business API, Telegram, Google Sheets, HTML/JS

## العربية

**Dawaa Pharmacy** مساعد ذكي لصيدلية مبني بـ n8n. العميل يبعت رسالة أو صورة روشتة على واتساب، والذكاء الاصطناعي يقرا الطلب ويطابق كل دواء مع الكتالوج في Google Sheets ويحجز الكمية. لو الصنف مش متاح، البوت يقترح بدائل بنفس المادة الفعالة والتركيز. الأدوية الخاضعة للرقابة وأي طلب الذكاء الاصطناعي مش متأكد منه بيروحوا للصيدلي، وهو يوافق أو يرفض بضغطة على تيليجرام.

النظام كمان بينهي الحجوزات المنتهية تلقائياً، وبينشر قايمة إعادة الطلب كل يوم، وبيسجل أي خطأ في الـ workflows.

**Dawaa Pulse** هو داشبورد المتابعة (index.html): المخزون مقابل حد إعادة الطلب، وحالات الحجوزات، وسجل الأخطاء. أسماء العملاء مخفية وأرقام الهواتف مش بتظهر.

**التقنيات:** n8n، WhatsApp Business API، Telegram، Google Sheets، HTML/JS
