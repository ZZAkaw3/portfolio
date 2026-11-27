ПАПКА ДЛЯ СКРИНШОТОВ ПРОЕКТОВ ПОРТФОЛИО
=======================================

Положите в папку public/images/ реальные скриншоты трёх опубликованных сайтов
(формат WebP, качество 80-85% для быстрой загрузки):

1. VERTEX MOTORS (https://zzakaw3.github.io/vertex-motors/)
   - public/images/vertex-motors-desktop.webp  -> 1440 x 900 px (первый экран на ПК)
   - public/images/vertex-motors-mobile.webp   -> 390 x 780 px  (первый экран на смартфоне)

2. FLORA (https://zzakaw3.github.io/flora/)
   - public/images/flora-desktop.webp          -> 1440 x 900 px (первый экран с цветком на ПК)
   - public/images/flora-catalog.webp          -> 1200 x 900 px (фрагмент каталога букетов)

3. Мануфактура Кофе (https://zzakaw3.github.io/cafe/)
   - public/images/cafe-desktop.webp           -> 1440 x 900 px (первый экран на ПК)
   - public/images/cafe-menu.webp              -> 1200 x 900 px (фрагмент меню напитков)

Как работает портфолио до добавления скриншотов:
- В главных окнах браузера (desktop + mobile) автоматически включается
  отложенный масштабируемый live-предпросмотр опубликованных сайтов.
- В дополнительных блоках каталога FLORA и меню Мануфактура Кофе показаны
  реальные оптимизированные фотографии из папки public/images/assets/.
- Как только вы положите указанные выше 6 .webp-файлов в public/images/,
  сайт автоматически переключится на них без единого iframe.

Настройки ссылок и Telegram находятся в объекте CONFIG внизу файла index.html.
