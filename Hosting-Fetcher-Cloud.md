# Hosting-Fetcher-Cloud: Автоматизация деплоя

Механизм **Hosting-Fetcher-Cloud** предназначен для автоматической синхронизации контента между репозиторием GitHub и серверами Timeweb.

## 1. Архитектура решения
Система работает на базе GitHub Actions и использует протокол SSH для передачи файлов.

### Компоненты:
*   **Source:** Репозиторий `referturnet/refertur.net`
*   **CI/CD:** GitHub Actions (`deploy.yml`)
*   **Destination:** Timeweb Cloud (VDS/VPS)
*   **Transport:** `rsync` over SSH

## 2. Схема синхронизации
1. При пуше в ветку `main` срабатывает ворклоу.
2. Файлы паттернов и ассеты темы синхронизируются с папкой `/var/www/html/wp-content/themes/refertur-child/`.
3. Скрипты `cloud-init` выполняют первичную настройку окружения.

---

## FAQ: Часто задаваемые вопросы

### Как работает синхронизация?
Механизм использует GitHub Actions для автоматического обновления файлов на сервере Timeweb Cloud через безопасное SSH-соединение.

### Безопасно ли это?
Да, SSH-ключи хранятся в зашифрованных Secrets репозитория.

---

## Инструкция (HowTo): Настройка
1. Сгенерируйте SSH-ключи.
2. Добавьте приватный ключ в Secrets репозитория.
3. Проверьте путь назначения в `deploy.yml`.

---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Настройка Hosting-Fetcher-Cloud",
  "step": [
    {"@type": "HowToStep", "text": "Генерация ключей"},
    {"@type": "HowToStep", "text": "Настройка Secrets"},
    {"@type": "HowToStep", "text": "Запуск деплоя"}
  ]
}
</script>