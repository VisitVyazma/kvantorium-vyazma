# Кванториум Вязьма

Сайт детского технопарка «Кванториум» в Вязьме (сине-белый хайтек стиль).

**Репозиторий:** https://github.com/VisitVyazma/kvantorium-vyazma

---

## CI/CD

### 1. GitHub Pages (уже настроен)

При каждом push в `main` сайт автоматически публикуется на GitHub Pages.

После первого запуска Actions включи Pages:
1. Settings → Pages
2. Source: **GitHub Actions**

Ссылка будет: `https://visitvyazma.github.io/kvantorium-vyazma/`

### 2. Vercel (автодеплой)

Workflow: `.github/workflows/deploy-vercel.yml`

**Один раз настрой секреты:**

1. Зайди на [vercel.com/account/tokens](https://vercel.com/account/tokens) → создай токен
2. В Vercel создай проект (Import Git Repository → `kvantorium-vyazma`) **или** через CLI:
   ```bash
   npx vercel link
   ```
3. Скопируй значения:
   - `VERCEL_TOKEN` — токен из шага 1
   - `VERCEL_ORG_ID` — из `.vercel/project.json` (поле `orgId`)
   - `VERCEL_PROJECT_ID` — из `.vercel/project.json` (поле `projectId`)

4. В GitHub: **Settings → Secrets and variables → Actions → New repository secret**
   - добавь `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`

После этого каждый push в `main` будет деплоить сайт на Vercel в production.

---

## Локальный просмотр

Просто открой `index.html` в браузере.
