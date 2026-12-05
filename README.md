# QA Playwright Portfolio

Playwright test suite for a demo SaaS dashboard (React + TypeScript) built for this repo: 59 tests, run on 3 browser projects (Chromium, Firefox, Mobile Safari / WebKit) = 177 test runs.

## Screenshots

### Dashboard
![Dashboard](docs/screenshots/02-dashboard.png)

### Dark Mode
![Dashboard Dark](docs/screenshots/03-dashboard-dark.png)

### Login
![Login](docs/screenshots/01-login.png)

### Settings
![Settings](docs/screenshots/04-settings.png)

### Mobile View
<img src="docs/screenshots/05-mobile.png" alt="Mobile" width="300">

### Test Report
![Test Report](docs/screenshots/06-test-report.png)

## What's Inside

**Application** (`/app`)
- React + TypeScript + Tailwind CSS 4
- Authentication flow (login/logout with modal confirmation)
- Dashboard: stats, activity feed, alerts, data table with search/sort
- Settings with form validation
- Dark/Light mode toggle
- Toast notifications
- Responsive sidebar (collapsible on desktop, overlay on mobile)

**Test Suite** (`/tests`) - 59 tests × 3 browser projects

| File | Tests |
|------|-------|
| `e2e/auth.spec.ts` | 5 |
| `e2e/dashboard.spec.ts` | 7 |
| `e2e/modal.spec.ts` | 6 |
| `e2e/theme.spec.ts` | 6 |
| `e2e/toast.spec.ts` | 6 |
| `e2e/responsive.spec.ts` | 13 |
| `forms/login-validation.spec.ts` | 6 |
| `accessibility/a11y.spec.ts` | 10 |

Last local run: Chromium project, 59/59 passed.

## Quick Start

```bash
npm install
cd app && npm install && cd ..
npx playwright install
npm test
```

## Project Structure

```
├── app/
│   ├── src/
│   │   ├── components/     # StatCard, DataTable, Modal, Toast...
│   │   ├── pages/          # Login, Dashboard, Settings
│   │   └── layouts/        # DashboardLayout (responsive sidebar)
│   └── ...
│
├── tests/
│   ├── e2e/
│   │   ├── auth.spec.ts
│   │   ├── dashboard.spec.ts
│   │   ├── modal.spec.ts
│   │   ├── theme.spec.ts
│   │   ├── toast.spec.ts
│   │   └── responsive.spec.ts
│   │
│   ├── forms/
│   │   └── login-validation.spec.ts
│   │
│   └── accessibility/
│       └── a11y.spec.ts
│
└── playwright.config.ts
```

## Test Commands

| Command | Purpose |
|---------|---------|
| `npm test` | Run all tests |
| `npm run test:headed` | Watch tests run |
| `npm run test:ui` | Interactive UI mode |
| `npm run report` | Open HTML report |

## What Each Test Category Validates

### E2E Tests
- Login/logout flows
- Modal dialogs (focus trap, keyboard navigation)
- Theme toggle persistence
- Toast notifications
- Responsive navigation (mobile/desktop)
- Data table interactions

### Form Tests (login)
- Required fields
- Email format and password length
- Error messages cleared on input
- Loading state during submission

### Accessibility Tests
- axe-core scans (WCAG 2.0/2.1 A and AA tags) on login, dashboard and settings, failing on serious or critical violations
- Keyboard navigation
- Screen reader support (ARIA, labels)
- Focus management

## Tech Stack

- **App**: Vite, React 19, TypeScript, Tailwind CSS 4
- **Tests**: Playwright, axe-core
- **CI**: example GitHub Actions workflow in `.github/workflows/playwright.yml`

## License

MIT, see [LICENSE](LICENSE).

---

**Ana Flavia Roca Rojas** — SDET · AI & Data Quality
[github.com/anafrr-06](https://github.com/anafrr-06)
