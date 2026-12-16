# Jamoa uchun loyiha holati va ish tartibi

Repository: https://github.com/asadbekqulboyev/emotion-dataset-studio

## Hozirgi holat

- `main` branch GitHub’ga yuborilgan va hozir UI, label papkalari, `models/README.md` болон Pages workflow’г агуулж байна.
- `dataset/` дотор `xursand/`, `jahldor/`, `neytral/`, `xafa/` хавтаснууд placeholder-той. Одоогоор бодит dataset зураг байхгүй.
- `index.html` нь зураг оруулах, дөрвөн label-аас сонгох, сонгосон хавтас руу файлыг хуулах интерфейс. Зураг сонголт зөвхөн тухайн компьютерт ажиллана; браузерийн File System Access API ашиглана.
- `.github/workflows/pages.yml` нь `main` руу push хийхэд зөвхөн `index.html`-г GitHub Pages-д deploy хийхээр тохируулагдсан. Dataset зураг болон модель файлуудыг сайт руу deploy хийхгүй. Эхний deploy оролдлого Pages repo-д идэвхжээгүйгээс бүтэлгүйтсэн; workflow-д автоматаар enable хийх тохиргоо нэмсэн.
- Дараагийн push дараа **Actions** дээр workflow амжилттай эсэхийг шалга. Автоматаар идэвхжүүлэхэд эрх хүрэхгүй бол эзэмшигч GitHub **Settings → Pages → Build and deployment → Source: GitHub Actions** гэж гараар сонгоод workflow-ийг дахин ажиллуулна. Тэр хүртэл сайт deploy болсон гэж үзэхгүй.
- Репозитор одоогоор Public харагдаж байна. Dataset-д хүний нүүр/сэтгэл хөдлөлийн зураг оруулахын өмнө эзэмшигчийн зөвшөөрөл, өгөгдөл хамгаалалт, repository-ийн visibility-г нягтал.

## Үүрэг хариуцлага

- **Asadbek:** PM, issue/ажлыг хуваарилах, PR хянах, `main`-д нэгтгэх.
- **Sardorbek:** dataset цуглуулах, зөвшөөрөл ба лиценз шалгах, дөрвөн label-аар ангилж чанарыг шалгах.
- **Sanjarbek:** `models/` хэсгийн model сургалт, туршилт ба үр дүнгийн баримтжуулалт.
- **Ruxshona, Dinara:** UI/UX ба web interface сайжруулалт, гар утас/desktop тест.

## Git workflow

1. `main`-ийг `git pull`-аар шинэчил.
2. Ажил тус бүрт `feature/ui-...`, `data/label-check` эсвэл `model/...` шиг branch нээ.
3. Зөвхөн өөрийн task-ийн өөрчлөлтөө commit хий. Бодит зураг, хувийн мэдээлэл, том model weights-ийг зөвшөөрөлгүйгээр Git-д бүү оруул.
4. GitHub дээр Pull Request нээгээд юу хийсэн, хэрхэн шалгаснаа бич.
5. PM review хийсний дараа `main`-д merge хийнэ. Merge бүр Pages deployment workflow-ийг ажиллуулна.

## Хандалтын тухай

GitHub-д хавтас тус бүрийн collaborator permission байхгүй. Write эрхтэй хүн бүх repository-г өөрчилж чадна. Гишүүд private repo-д нэмэгдээгүй бол PR илгээхдээ fork ашиглана; Public repo-г хүн бүр үзэж болно, гэхдээ шууд push хийх эрх автоматаар олдохгүй. Repository эзэмшигч GitHub дээр Settings → Collaborators руу орж username-аар invite явуулна.
