# Hex Duel — просмотр карт

Статическая страница со всеми картами Tactical Hex Duel: арт, статы, цена, текст способностей, фильтр по фракциям,
листание открытой карты (стрелки, кнопки, свайп) и краткие правила со схемами (`#rules`).
Открыть: https://bittrine.github.io/hexduel-cards/

`index.html` — исходник вьювера и правил (редактируется здесь). `cards.js` и `art/` собираются из репозитория `hexduel`:
`python3 tools/cardview/build.py . <out>`, затем скопировать `<out>/cards.js` и `<out>/art` сюда. `img/` — тайлы, города (`town_*.webp`, 256 px) и значки маны из `hexduel/assets`.
