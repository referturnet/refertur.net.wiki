# Hosting Fetcher & Cloud Setup (Timeweb)

Для обеспечения максимальной производительности и SEO-результатов refertur.net, мы используем гибридную схему хостинга.

## 1. Рекомендуемые решения

### ☁️ Timeweb Cloud (VDS/VPS)
*Оптимально для AI-агентов, Docker-контейнеров и кастомных WP-сборок.*
- **Скидка 20%:** промокод `referturcloud20`
- **🔗 Ссылка:** [Активировать скидку в Cloud](https://timeweb.cloud/?i=35886)

### 🌐 Виртуальный хостинг (Shared)
*Для быстрых MVP и лендингов.*
- **1 месяц в подарок:** промокод `referturmonth`
- **🔗 Ссылка:** [Получить бонус в Hosting](https://timeweb.com/ru/?i=35886)

---

## 2. Автоматизация (Fetcher Logic)
В проекте реализован механизм фетчинга контента из репозитория GitHub на сервер Timeweb Cloud.

### Схема синхронизации:
1. **GitHub Actions:** При каждом пуше в `main` срабатывает ворклоу `deploy.yml`.
2. **rsync over SSH:** Файлы паттернов и ассеты темы синхронизируются с папкой `/var/www/html/wp-content/themes/refertur-child/`.

---

## FAQ: Часто задаваемые вопросы

### Как работает Hosting-Fetcher-Cloud?
Механизм использует GitHub Actions для автоматического обновления файлов темы и плагинов на сервере Timeweb Cloud через безопасное SSH-соединение (rsync).

### Безопасно ли хранить ключи в GitHub?
Да, все SSH-ключи и доступы хранятся в зашифрованном виде в GitHub Secrets, что исключает их попадание в открытый доступ.

## Инструкция (HowTo): Настройка синхронизации

1. **Генерация ключей:** Создайте пару SSH-ключей на локальной машине.
2. **Настройка Secrets:** Добавьте приватный ключ в `GITHUB_TOKEN` и `SERVER_IP` в репозиторий.
3. **Активация Workflow:** Пуш в ветку `main` запустит автоматический деплой.

---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Как работает Hosting-Fetcher-Cloud?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Механизм использует GitHub Actions для автоматического обновления файлов темы и плагинов на сервере Timeweb Cloud через SSH/rsync."
      }
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Настройка Hosting-Fetcher-Cloud",
  "step": [
    {
      "@type": "HowToStep",
      "text": "Генерация SSH ключей"
    },
    {
      "@type": "HowToStep",
      "text": "Добавление Secrets в GitHub"
    },
    {
      "@type": "HowToStep",
      "text": "Запуск ворклоу деплоя"
    }
  ]
}
</script>
3. **Cloud-init:** Скрипты первичной настройки Ubuntu 22.04.

---

## 3. Мониторинг и репутация
Для контроля качества ответов AI и отзывов клиентов мы используем:
👉 **[MyReviews.dev](https://myreviews.dev/?i=35886)** — интеграция с Google Maps, Яндекс.Картами и 2GIS.

---
© 2026 refertur.net | Партнер Timeweb
