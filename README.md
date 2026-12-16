# His — Emotion Dataset Studio

Brauzerda ishlaydigan, rasmlarni to‘rtta emotsiya bo‘yicha belgilash va dataset papkalariga nusxalash uchun sodda interfeys.

## Emotsiya papkalari

- `dataset/xursand/`
- `dataset/jahldor/`
- `dataset/neytral/`
- `dataset/xafa/`

## Ishlatish

1. `index.html` faylini Chrome yoki Edge’da oching.
2. **Dataset papkasini tanlash** orqali `dataset` papkasini ko‘rsating. Brauzer yozish ruxsatini so‘rasa, ruxsat bering.
3. **Rasmlarni tanlash** tugmasi yoki drag-and-drop orqali rasmlarni yuklang.
4. Rasmni tekshirib, mos emotsiya tugmasini bosing. Klaviaturadagi `1`–`4` tugmalari ham ishlaydi.
5. Fayl tegishli papkaga nusxalanadi; nomi takrorlansa, mavjud fayl ustiga yozilmasligi uchun yangi nom beriladi.

Rasmlar brauzer ichida yuklanmaydi — ular tanlangan papkaga bevosita saqlanadi. Papkaga bevosita saqlash uchun File System Access API qo‘llaydigan brauzer kerak (masalan, Chrome yoki Edge).

## Jamoa bilan ishlash

- **Asadbek** — Project Manager (PM), loyiha boshqaruvi va yakuniy birlashtirish.
- **Sardorbek** — dataset yig‘ish va label’larni tekshirish.
- **Sanjarbek** — `models/` papkasidagi model ishlari.
- **Ruxshona va Dinara** — UI/UX va web interfeys.

Har bir vazifa uchun alohida branch ochib, `main` branch’ga Pull Request orqali qo‘shing. Dataset namunalari va model natijalarini commit qilishdan avval ularning litsenziyasi/ruxsatini hamda GitHub fayl hajmi cheklovlarini tekshiring. Katta fayllar uchun Git LFS yoki alohida storage ishlating.

### GitHub ruxsatlari haqida

GitHub repository collaborator ruxsatini papka bo‘yicha cheklamaydi: repository’ga Write huquqi olgan kishi butun repository tarkibini o‘zgartira oladi. `dataset/` yoki `models/` bilan ruxsatni alohida cheklash kerak bo‘lsa, ularni alohida repository’larda yuritish kerak. `CODEOWNERS` review so‘rashni tartiblaydi, lekin papka darajasidagi yozish ruxsatini xavfsiz tarzda cheklamaydi.

GitHub repository: https://github.com/asadbekqulboyev/emotion-dataset-studio. GitHub дээр харагдаж буй одоогийн төлөв нь Public; хүний зураг оруулахаас өмнө visibility болон зөвшөөрлийг нягтална уу. Deploy/гишүүн нэмэх заавар [TEAM-HANDOFF.md](TEAM-HANDOFF.md)-д байна.
