QUEST 13 — сайт (index.html + 404.html)

ПУБЛИКАЦИЯ ЧЕРЕЗ GITHUB PAGES (бесплатно)
 1. github.com → New repository → имя, например quest13 → Public → Create.
 2. Add file → Upload files → перетащите ВСЁ содержимое этой папки (index.html, 404.html,
    .nojekyll, папки fonts, img, vendor). Важно: файлы в корне репозитория, а не в папке quest13/.
 3. Commit changes.
 4. Settings → Pages → Source: Deploy from a branch → Branch: main, папка / (root) → Save.
 5. Через 1–2 минуты сайт откроется по адресу https://ИМЯ.github.io/quest13/
 6. Свой домен (например quest13.kz): Settings → Pages → Custom domain, у регистратора домена
    добавить CNAME-запись на ИМЯ.github.io (или A-записи GitHub). Включить Enforce HTTPS.
 404.html GitHub отдаёт сам для несуществующих адресов.

Обновление: заменить файлы в репозитории (Upload files) → сайт обновится за 1–2 минуты.

ЧТО ЕЩЁ ЗАПОЛНИТЬ
 - Битрикс24: CFG.B24_ENDPOINT в index.html (адрес прокси/вебхука crm.lead.add). Ключ вебхука
   НЕ вставлять прямо в index.html: GitHub Pages публичный. Пока пусто, заявки уходят в WhatsApp.
 - Ссылка на политику конфиденциальности (подвал, жёлтая рамка).
 - Карта: точка «Сарыарка 3» приблизительная, для «Сейфуллина 5» только ссылка на 2ГИС.

Афиши (img/night.jpg, freddy.jpg, anna.jpg) и логотип (img/logo.png) взяты из Instagram @astana_quest_13
(обложки закреплённых Reels и фото профиля). Логотип там всего 150×150 px: попросите у клиента исходник
и замените img/logo.png и img/logo@2x.png. Цены на «Ночной визит» и «Тайну Аннабель» не указаны: «по запросу».
Шрифты: Oswald, Lora, IBM Plex Mono (SIL OFL). three.js r160 (MIT) в vendor/.
