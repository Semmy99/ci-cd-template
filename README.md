# CI/CD Template

Шаблон для быстрого старта CI/CD с GitHub Actions + Infisical + Docker.

## Стек

- **CI/CD**: GitHub Actions
- **Секреты**: Infisical
- **Контейнеры**: Docker Compose
- **Структура**: монорепо (frontend + backend)

---

## Что включено

```
.github/workflows/
├── ci.yml           # Lint + TypeScript проверка на каждый PR и push в dev
├── deploy-dev.yml   # Деплой на dev-сервер при push в ветку dev
└── deploy-prod.yml  # Деплой на prod-сервер при push в ветку master

.infisical.json      # Привязка к проекту Infisical
```

---

## Чеклист подключения к новому проекту

### 1. Infisical

- [ ] Создать проект в [app.infisical.com](https://app.infisical.com)
- [ ] Создать два окружения: `dev` и `prod`
- [ ] Заполнить секреты в каждом окружении
- [ ] Создать Machine Identity → Universal Auth → получить `Client ID` и `Client Secret`
- [ ] Добавить Machine Identity в проект с ролью **Developer**
- [ ] Скопировать **Project ID** из Settings → General
- [ ] Скопировать **Project Slug** из Settings → General
- [ ] Обновить `.infisical.json` — вставить реальный `workspaceId`

### 2. GitHub Secrets

Добавить в репозитории → Settings → Secrets and variables → Actions:

| Secret | Описание |
|---|---|
| `INFISICAL_CLIENT_ID` | Client ID из Machine Identity |
| `INFISICAL_CLIENT_SECRET` | Client Secret из Machine Identity |

### 3. Workflows

В файлах `deploy-dev.yml` и `deploy-prod.yml` заменить:

```yaml
project-slug: "YOUR_INFISICAL_PROJECT_SLUG"  # → реальный slug проекта
```

В блоке SSH деплоя (раскомментировать и заменить):

```yaml
cd /opt/YOUR_PROJECT_NAME  # → реальное имя папки на сервере
```

Добавить в GitHub Secrets для деплоя:

| Secret | Описание |
|---|---|
| `DEV_SERVER_HOST` | IP адрес dev-сервера |
| `DEV_SERVER_USER` | SSH пользователь (обычно `root` или `ubuntu`) |
| `DEV_SSH_KEY` | Приватный SSH ключ для dev-сервера |
| `PROD_SERVER_HOST` | IP адрес prod-сервера |
| `PROD_SERVER_USER` | SSH пользователь prod-сервера |
| `PROD_SSH_KEY` | Приватный SSH ключ для prod-сервера |

### 4. Проект

- [ ] Убедиться что есть `frontend/package-lock.json` и `backend/package-lock.json` (не в .gitignore)
- [ ] Убедиться что есть `.eslintrc.json` в `frontend/` и `backend/`
- [ ] Убедиться что есть `tsconfig.json` в `frontend/` и `backend/`
- [ ] Команды `npm run lint` и `npx tsc --noEmit` работают локально
- [ ] Настроен `docker-compose.yml`, `docker-compose.dev.yml`, `docker-compose.prod.yml`

### 5. Ветки

```bash
git checkout -b dev
git push origin dev
```

---

## Стратегия веток

```
feature/* → dev (через PR)
dev       → деплой на dev-сервер автоматически
dev       → master (через PR)
master    → деплой на prod-сервер автоматически
```

---

## Настройка VPS (когда будет сервер)

```bash
# На сервере установить Docker
curl -fsSL https://get.docker.com | sh

# Склонировать проект
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git /opt/YOUR_PROJECT_NAME

# Раскомментировать SSH деплой в workflows
# Заполнить GitHub Secrets: SERVER_HOST, SERVER_USER, SSH_KEY
```

---

## Локальный запуск

```bash
# Установить Infisical CLI
# Windows: winget install Infisical.Infisical
# Mac/Linux: brew install infisical/get-cli/infisical

# Логин
infisical login

# Запуск с секретами из Infisical
infisical run --env=dev -- docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```
