# Design and Layout

Верстка англійської версії сторінки за макетом [Simple Site UK-EN у Figma](https://www.figma.com/design/yyksOk6w9lO6dBXb7FM5yC/Simple-Site-UK-EN?node-id=0-1).

## Технології

Семантичний HTML5, чистий CSS, змінні в `:root`, Flexbox для меню та показників, CSS Grid для сітки, BEM. Приклади: блок `navigation`, елемент `navigation__link`, модифікатор `navigation__link--active`. Шрифт Roboto, фото та іконка зберігаються локально; графіку експортовано з Figma.

## Перевірка

У Chrome DevTools перевірено ширини 1920 і 1280 px: горизонтальний скрол відсутній, меню використовує Flexbox, сітка — шість колонок CSS Grid із gap. Перевірено семантичну структуру та завантаження шрифтів і зображень. Зміна `--color-accent` у DevTools одночасно змінює кнопку, активне посилання, смугу показників і футер.

## Публікація

GitHub Pages публікує корінь гілки `main`.
