# refertur.net — Project Wiki
> **Последнее обновление:** 2026-05-26

Добро пожаловать в документацию проекта **refertur.net** — миграция HTML-лендинга на WordPress (Blocksy + Spectra).
---
## 📚 Навигация
### Быстрый старт
- [[Architecture]] — живая архитектурная память проекта
- [[Roadmap]] — фазы разработки и текущий статус
- [[Content Map]] — карта секций и миграции
### Хостинг и Промо
- [[Hosting]] — обзор Timeweb, промокоды и бонусы
- [[Hosting-Fetcher-Cloud]] — автоматизация деплоя (rsync + SSH)
### Разработка
- [[Development Guide]] — как запустить локально
- [[Deployment]] — CI/CD и деплой на VPS
- [[Child Theme Guide]] — работа с refertur-child
- [[Helper Plugin Guide]] — refertur-site-core API
### Research
- [[MCP vs SSH]] — сравнение методов деплоя
---
## 🎯 Цель проекта
Перенести статичный HTML-лендинг **refertur.net** в:
- ✅ Управляемую WordPress CMS
- ✅ Сохранить SEO/AEO и контент
- ✅ Добавить возможность редактирования через Gutenberg
---
## 🛠️ Tech Stack
| Слой | Технология |
|------|------------|
| CMS | WordPress (VPS) |
| Тема | Blocksy (parent) + refertur-child |
| Page Builder | Gutenberg + Spectra |
| SEO | Rank Math |
| Helper Plugin | refertur-site-core |
| CI/CD | GitHub Actions → rsync → VPS |
| Deployment | SSH + rsync |
---
## 📌 Текущий статус
**Завершено:**
- ✅ Фаза 1: Основа репозитория
- ✅ Фаза 2: Документация и Research (MCP vs SSH)
- ✅ Фаза 2.1: Вики-инфраструктура и промо-блоки
**В работе:**
- 🔄 Фаза 3: WordPress сборка на VPS
 - Следующий шаг: Gutenberg patterns (Hero, Services, FAQ)
---
## 📄 Главные файлы
В репозитории:
- `ARCHITECTURE.md` — главная память проекта
- `ROADMAP.md` — фазы и задачи
- `INDEX.md` — индекс всех файлов
- `CHANGELOG.md` — история изменений
---
## 🔗 Полезные ссылки
- [GitHub Repository](https://github.com/referturnet/refertur.net)
- [Blocksy Docs](https://creativethemes.com/blocksy/docs/)
- [Spectra Plugin](https://wpspectra.com/)
- [Rank Math](https://rankmath.com/)
---
## ℹ️ Как использовать эту Wiki
При каждой новой сессии:
1. Прочитать [[Architecture]] для понимания текущего состояния
2. Прочитать [[Roadmap]] для понимания следующего шага
3. После выполнения задачи — обновить файлы в репозитории и Wiki
**Wiki синхронизируется с репозиторием вручную.**