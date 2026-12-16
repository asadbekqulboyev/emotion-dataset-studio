# Jamoa uchun loyiha holati va ish tartibi

Repository: https://github.com/asadbekqulboyev/emotion-dataset-studio

## Hozirgi holat

- `main` branch GitHub’ga yuborilgan. Unda web UI, dataset label papkalari, `models/README.md` va GitHub Pages workflow bor.
- `dataset/` ichida `xursand/`, `jahldor/`, `neytral/`, `xafa/` papkalari tayyor, hozircha haqiqiy dataset rasmlari yo‘q.
- `index.html` rasmlarni navbatga qo‘shish, to‘rtta label’dan birini tanlash va rasmni kompyuterdagi tanlangan papkaga nusxalash UI’iga ega. Saqlash uchun Chrome yoki Edge kabi File System Access API qo‘llaydigan brauzer ishlating.
- `.github/workflows/pages.yml` `main` branch’ga push bo‘lganda faqat `index.html` faylini GitHub Pages’ga deploy qilishga sozlangan. Dataset va model fayllari web-saytga deploy qilinmaydi.
- **Deploy hozircha muvaffaqiyatli emas.** Actions’dagi ikki urinish Pages hali yoqilmagani va workflow tokeniga yoqish ruxsati berilmagani sababli tugadi. Repository egasi GitHub’da **Settings → Pages → Build and deployment → Source: GitHub Actions** ni tanlab, keyin workflow natijasini tekshirishi kerak.
- Repository hozir Public. Haqiqiy odamlarning yuz yoki emotsiya suratlarini qo‘shishdan oldin rozilik, ma’lumotlar xavfsizligi va repository ko‘rinishini tekshiring.

## Vazifalar

- **Asadbek:** PM — vazifalarni taqsimlash, PR’larni ko‘rib chiqish va `main`’ga birlashtirish.
- **Sardorbek:** dataset yig‘ish va to‘rtta label bo‘yicha sifat nazorati.
- **Sanjarbek:** `models/` qismida modelni tayyorlash, sinash va natijalarni hujjatlashtirish.
- **Ruxshona va Dinara:** UI/UX va web interfeysni yaxshilash, kompyuter hamda telefonda sinash.

## Ish tartibi

1. `main` branch’ni yangilang.
2. Har bir vazifa uchun alohida branch oching, masalan `feature/ui-improvements`, `data/label-check` yoki `model/baseline`.
3. O‘z vazifangizga tegishli o‘zgarishlarni commit qiling. Ruxsatsiz shaxsiy suratlar yoki katta model fayllarini Git’ga qo‘shmang.
4. GitHub’da Pull Request ochib, nima o‘zgargani va qanday tekshirilganini yozing.
5. PM ko‘rib chiqqandan keyin `main`’ga birlashtiriladi. Merge’dan keyin Pages workflow ishga tushadi.

## GitHub access

GitHub bitta repository ichida papkalar bo‘yicha alohida Write ruxsati bermaydi. Write huquqi olgan kishi butun repository’ni o‘zgartira oladi. Public repository’ni hamma ko‘ra oladi, lekin bu to‘g‘ridan-to‘g‘ri push qilish huquqini bermaydi. Repository egasi **Settings → Collaborators** bo‘limidan GitHub username orqali taklif yuboradi.

## Jamoaga yuboriladigan xabar

Ruxshona va Dinara uchun batafsil AI kelishuvi hamda GitHub branch/push/PR yo‘riqnomasi: [UIUX-GUIDE.md](UIUX-GUIDE.md).

Assalomu alaykum! Biz `emotion-dataset-studio` loyihasini jamoa bo‘lib rivojlantiryapmiz: https://github.com/asadbekqulboyev/emotion-dataset-studio

Hozirgi bosqich — xursand, jahldor, neytral va xafa emotsiyalari uchun dataset yig‘ish hamda tasniflash UI’ini yaxshilash. Sardorbek dataset va label sifatiga, Sanjarbek `models/` qismiga, Ruxshona va Dinara UI/UX hamda web interfeysga mas’ul. Asadbek PM sifatida vazifalarni muvofiqlashtiradi va PR’larni ko‘rib chiqadi.

Hozircha UI va papkalar tayyor, ammo haqiqiy dataset yig‘ilmagan va GitHub Pages deploy muvaffaqiyati tasdiqlanmagan. Pages’ni yoqish uchun repository egasi **Settings → Pages → Build and deployment → Source: GitHub Actions** ni tanlashi kerak. Shundan keyin Actions’dagi workflow natijasini tekshiramiz.

Iltimos, o‘z vazifangiz uchun alohida branch oching va `main`’ga to‘g‘ridan-to‘g‘ri push qilmang; Pull Request orqali yuboring. Haqiqiy odamlarning suratlarini qo‘shishdan oldin rozilik va maxfiylikni tekshiring — repository hozircha Public.
