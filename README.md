# BloodBuddy

BloodBuddy is a React and Vite browser prototype for coordinating emergency blood-donor requests. The app implementation is currently on the repository's `master` branch; the default `main` branch contains this documentation and repository metadata. The app is intended for demonstrations with fictional data, not for real medical or emergency use.

## Verified features

The `master` implementation provides:

- Sign-up and login using a name, Indian mobile number, password, blood type, age, and address details.
- Browser geolocation with validation for an India-like coordinate range and a Bangalore-area demo fallback.
- SOS blood requests using the signed-in user's blood type and location.
- Nearby active-request filtering within 10 km using the app's blood-type compatibility table.
- Donor acceptance and phone links for requesters and donors.
- Browser-local persistence for users, requests, and the current session.

These features are implemented entirely in the browser. Data created in one browser is not synchronized with other users or devices.

## Tech stack

- React 19
- Vite 7
- JavaScript and JSX
- `lucide-react` icons
- Browser Geolocation API and `localStorage`
- ESLint 9

## Project structure (`master`)

```text
.
├── .github/workflows/deploy.yml  # GitHub Pages workflow
├── index.html                    # Vite HTML entry point
├── package.json                  # Scripts and dependencies
├── package-lock.json             # Locked npm dependency tree
├── public/                       # Static public assets
├── src/
│   ├── App.jsx                   # Auth, dashboard, SOS, and request UI/logic
│   ├── storage.js                # localStorage wrapper exposed as window.storage
│   ├── main.jsx                  # React application entry point
│   ├── App.css                   # App stylesheet
│   ├── index.css                 # Global stylesheet
│   └── assets/                   # Bundled assets
├── vite.config.js                # Vite configuration
├── eslint.config.js              # ESLint configuration
└── netlify.toml                  # Netlify build configuration
```

## Requirements

- Node.js `^20.19.0` or `>=22.12.0` (required by the current Vite dependency tree)
- npm
- A modern browser

The app requests location permission during sign-up. Browser geolocation normally requires a secure context; `localhost` is suitable for local development. No environment variables are defined by the source or package configuration.

## Run locally

Because the app is on `master`, fetch and switch branches first:

```sh
git fetch origin
git switch --track origin/master
npm ci
npm run dev
```

Open the local URL printed by Vite. The available scripts are:

```sh
npm run build    # create a production build in dist/
npm run preview  # preview the production build locally
npm run lint     # run ESLint
```

## Deployment

`master` includes a GitHub Pages workflow at `.github/workflows/deploy.yml` that runs on pushes to `master`, and `vite.config.js` uses relative asset paths. The workflow currently selects Node.js 18, while the current Vite dependency requires Node.js 20.19+ or 22.12+, so the deployment configuration should be updated before relying on it. `netlify.toml` is also present for Netlify configuration, and `package.json` includes a `deploy:netlify` script.

## Checks and status

A production build was verified with `npm run build`. `npm run lint` currently reports three errors and one warning in `src/App.jsx` (unused catch bindings, an unused decline-handler parameter, and a React effect dependency warning). There is no automated test suite in the repository.

This is a prototype rather than a production donor network. It has no backend, notifications, cross-device synchronization, identity verification, secure authentication, or medical-data protections. It stores account details—including plaintext passwords—in browser storage. Use only fictional/test data.

## Screenshots

No screenshots are included in the repository.
