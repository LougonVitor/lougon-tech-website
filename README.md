# 🌐 Lougon.tech Website

Company website for **Lougon.tech** and the landing page for **Profitly**. Built with React + TypeScript on Vite and deployed automatically to Hostinger through GitHub Actions.

> 🔗 Live at [lougon.tech](https://lougon.tech) · [lougon.tech/profitly](https://lougon.tech/profitly)

---

## 📷 Preview

![Home](docs/images/home.jpg)

| Products | Profitly landing page |
| --- | --- |
| ![Products](docs/images/products.jpg) | ![Profitly landing page](docs/images/profitly-landing.jpg) |

---

## ✨ Features

- Company home page with hero, products, highlights, statistics and contact sections.
- Dedicated **Profitly** landing page with plans and lead capture forms.
- Leads from the Free and Founder plans are sent to **Google Sheets** through a webhook.
- Floating WhatsApp button and pre-filled contact links.
- Each page has its own HTML entry, so title, description and social preview image are page-specific.
- All content is in Brazilian Portuguese.

## 📂 Project Structure

```
front-end/
├── src/
│   ├── components/   # Home sections: header, hero, products, contact…
│   ├── config/       # External links (WhatsApp, e-mail) and section anchors
│   └── pages/
│       ├── home/     # Home page composition
│       └── profitly/ # Profitly landing: sections/, components/ and data/
├── profitly/index.html   # HTML entry for /profitly
├── index.html            # HTML entry for /
└── public/.htaccess      # Sends every route to index.html on Hostinger
```

Shared values such as the Founder plan price, number of spots and launch date live in `src/pages/profitly/data/constants.ts`.

## 🛠️ Tech Stack

- **React** ⚛️
- **TypeScript** 🔷
- **Vite** ⚡
- **React Router** 🧭
- **GitHub Actions** (FTP deploy to Hostinger) 🚀

## 🚀 Running Locally

```sh
cd front-end
npm install
npm run dev
```

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the dev server at http://localhost:5173 |
| `npm run build` | Type-checks (`tsc -b`) and builds to `dist/` |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Serves the production build |

### Lead capture

Copy `.env.example` to `.env` and set `VITE_GOOGLE_SHEETS_WEBHOOK_URL`. The full setup is in [`front-end/GOOGLE_SHEETS_SETUP.md`](front-end/GOOGLE_SHEETS_SETUP.md). Without this variable, leads are only logged to the console.

## 🔄 Deployment

Every push to `main` that changes `front-end/` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site and uploads it to Hostinger over FTP. Credentials are stored as repository secrets.

---

Made with ❤️ by [VitorLougon](https://github.com/LougonVitor)! 🚀
