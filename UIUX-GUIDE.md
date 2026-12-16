# Ruxshona va Dinara uchun UI/UX ish kelishuvi

**Repository:** https://github.com/asadbekqulboyev/emotion-dataset-studio

## Ko‘chirib yuboriladigan prompt

Assalomu alaykum, Ruxshona va Dinara! Bizning loyiha — xursand, jahldor, neytral va xafa emotsiyalari uchun dataset yig‘ishni osonlashtiradigan web interfeys.

### Maqsad va vazifalar

- Mavjud `index.html` interfeysini qulay, tushunarli va kompyuter hamda telefonda ishlaydigan qiling.
- Ish boshlashdan oldin UI bo‘limlarini o‘zaro taqsimlab, Asadbekka yozing. Masalan, biringiz rasm tanlash/navbat va label qo‘yish oqimini, ikkinchingiz layout, vizual dizayn va responsive holatlarni yaxshilasin.
- Bir faylni bir vaqtda parallel tahrirlamang. Bir xil joyni o‘zgartirish kerak bo‘lsa, oldindan kelishib oling.
- O‘zgarishni brauzerda tekshiring. PR’da nima o‘zgargani va kompyuter/telefonda qanday tekshirilganini yozing.

### AI bo‘yicha hozirgi kelishuv

Hozircha tayyor AI model yoki backend API ulanmagan. UI ichida rasmga label qo‘yish foydalanuvchi tomonidan qo‘lda bajariladi; model bashorati kabi ko‘rsatmang.

AI yordamchisidan g‘oya olish, kodni tushuntirish, test ssenariysi va xatolarni tekshirish uchun foydalanish mumkin. AI yozgan o‘zgarishni o‘qib chiqing, tekshiring va brauzerda sinagandan keyingina qabul qiling.

Haqiqiy odamlarning yuz suratlari, shaxsiy ma’lumotlari yoki ruxsatsiz/maxfiy datasetni tashqi AI xizmatlariga yubormang.

Keyinchalik modelni ulashdan oldin Sanjarbek bilan API shartlarini kelishing: so‘rov va javob formati, to‘rtta label nomi, ishonchlilik qiymati, xatolarni qayta ishlash va maxfiylik talablari. Faqat kelishuv va ishlaydigan model/API tayyor bo‘lgach integratsiya qiling. AI bashoratini foydalanuvchi tanlagan haqiqiy label’dan interfeysda aniq ajrating.

### GitHub’ga push qilish tartibi

Avval GitHub taklifini qabul qilganingizni tekshiring. Repository’da Write huquqi bo‘lmasa, branch’ni push qila olmaysiz. Repository’ni kompyuteringizga bir marta clone qiling va har bir vazifa uchun alohida branch oching.

Ruxshona, masalan, `feature/ui-ruxshona`, Dinara esa `feature/ui-dinara` branch’dan foydalansin. Har bir yangi vazifa oldidan `main` branch’ni yangilang va yangi branch oching:

```powershell
git clone https://github.com/asadbekqulboyev/emotion-dataset-studio.git
cd emotion-dataset-studio
git switch main
git pull origin main
git switch -c feature/ui-ruxshona
```

Dinara oxirgi qatorda `feature/ui-dinara` deb yozadi. O‘zgarishni tekshirgach kerakli faylni stage qilib, commit qiling va branch’ingizni GitHub’ga yuboring:

```powershell
git add index.html
git commit -m "Improve emotion labeling interface"
git push -u origin feature/ui-ruxshona
```

Dinara push qilishda branch nomini `feature/ui-dinara` qilib almashtiradi. Agar `README.md` yoki boshqa faylni o‘zgartirgan bo‘lsangiz, `git add` buyrug‘ida shu faylni ko‘rsating. Dataset rasmlari yoki maxfiy ma’lumotlarni tasodifan stage qilmang.

Keyin GitHub’da branch’ingizdan `main`’ga Pull Request ochib, maqsad, o‘zgarish va test natijasini yozing. `main`’ga to‘g‘ridan-to‘g‘ri push qilmang — Asadbek PR’ni ko‘rib chiqib birlashtiradi. Push huquqi bo‘yicha xato chiqsa, Asadbekka xabar bering va taklifni qabul qilganingizni tekshiring.

## Анхаарах зүйл

Repository hozir Public. Haqiqiy odamlarning suratlarini qo‘shishdan oldin ularning roziligi va maxfiylik shartlarini tekshiring. GitHub Pages deploy’i hozircha muvaffaqiyatsiz; repository egasi **Settings → Pages → Build and deployment → Source: GitHub Actions** ni tanlab, keyin **Actions** sahifasida natijani tekshirishi kerak.
