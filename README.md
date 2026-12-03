# 🧩 Design Patterns Cheatsheet

Интерактивный одностраничный справочник по паттернам проектирования GoF — как напоминалка: быстро открыть, быстро вспомнить, быстро применить.

## Что это

Все 23 классических паттерна из книги «Приёмы объектно-ориентированного проектирования» (Эрих Гамма и др., «банда четырёх»), разложенные по трём категориям:

- **Порождающие** (5) — Singleton, Factory Method, Abstract Factory, Builder, Prototype
- **Структурные** (7) — Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
- **Поведенческие** (11) — Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor

Каждый паттерн описан одинаково, чтобы читать было быстро:

- **суть** в одну строку;
- **метафора** из жизни;
- **когда использовать**;
- **пример кода** на JavaScript;
- **на заметку** — типичная ошибка или нюанс.

## Возможности

- 🔍 Живой поиск по названиям и описаниям (по-русски и по-английски), без перезагрузки страницы
- 🌙 Тёмная и светлая темы, выбор запоминается в localStorage
- 📦 Ноль зависимостей: чистые HTML + CSS + JS в одном файле
- 📴 Работает офлайн — скачал `index.html` и открыл, интернет не нужен

## Запуск

Ничего устанавливать не нужно:

```bash
git clone https://github.com/<ваш-ник>/design-patterns-cheatsheet.git
cd design-patterns-cheatsheet
# просто откройте index.html в браузере
```

Либо открыть страницу онлайн: `https://<ваш-ник>.github.io/design-patterns-cheatsheet/`

## Публикация на GitHub Pages

1. Создайте репозиторий `design-patterns-cheatsheet`.
2. Положите `index.html` в корень репозитория.
3. Settings → Pages → Source: **Deploy from a branch**, ветка `main`, папка `/ (root)`.
4. Через минуту сайт будет доступен по адресу вида `https://<ваш-ник>.github.io/design-patterns-cheatsheet/`.

Быстрый вариант через консоль:

```bash
git init
git add index.html README.md
git commit -m "Справочник паттернов проектирования"
git branch -M main
git remote add origin https://github.com/<ваш-ник>/design-patterns-cheatsheet.git
git push -u origin main
```

## Структура проекта

```
design-patterns-cheatsheet/
├── index.html   # вся страница: разметка, стили и логика в одном файле
└── README.md
```

## Идеи для развития

- [ ] Переключатель примеров кода: JavaScript / Python
- [ ] Ссылки на диаграммы классов для каждого паттерна
- [ ] Антипаттерны и различения близнецов (Proxy vs Decorator vs Adapter)
- [ ] Режим «карточки» для самопроверки, как в Anki

## Лицензия

MIT — пользуйтесь, копируйте, дорабатывайте свободно.
