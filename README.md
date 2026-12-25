# BloodBuddy

BloodBuddy is a React and Vite prototype for coordinating emergency blood-donor requests. The implementation is currently on the repository's existing [`master` branch](https://github.com/adithya6845/bloodbuddy---CodeX5/tree/master); the default `main` branch contains documentation only. The commands below apply after switching to `master`.

## What the app does

The `master` implementation provides:

- Local sign-up and login using a name, Indian mobile number, password, blood type, age, and address details.
- Browser geolocation for a user's location.
- An SOS request using the signed-in user's blood type.
- A list of active requests within 10 km for which the signed-in user's blood type is considered compatible by the app. Donors can accept a request and call the requester; request owners can see accepted donors and call them.
- Browser-local persistence for user and request data.

This is a front-end prototype, not a connected donor network: its data is stored in the current browser's `localStorage`, with no server or cross-device synchronization. A request created in one person's browser is not sent to other users. The app also stores account details, including passwords, in browser storage. Use only fictional/test data; do not enter real passwords or personal or medical information.

## Requirements

- Node.js `^20.19.0` or `>=22.12.0` (the Vite engine requirement recorded in `package-lock.json`).
- npm.
- A modern browser. Sign-up requests location permission; browser geolocation generally requires a secure context (localhost is suitable for local development).

No environment variables are defined by the source or package configuration.

## Get the app running

From a fresh clone, switch to the branch containing the app before installing dependencies:

```sh
git fetch origin
git switch --track origin/master
npm ci
npm run dev
```

Open the local URL printed by Vite. The app's main entry point is `src/main.jsx`; the interface and application logic are in `src/App.jsx`, and `src/storage.js` wraps `localStorage`.

To create and preview a production build:

```sh
npm run build
npm run preview
```

## Checks

There is no automated test script or test suite in the `master` branch. `npm run lint` is configured, but currently reports three errors and one warning in `src/App.jsx`: two unused `error` catch bindings, an unused `requestId` in the decline handler, and a missing-dependency warning for a React effect. In particular, the current decline handler only displays an alert and does not change request state.

During this review, `npm run build` completed successfully on Node.js 22.23.4; `npm run lint` failed with the issues above.

## Deployment status

The `master` branch contains a GitHub Pages workflow triggered by pushes to `master`. It configures Node.js 18, while the current Vite lockfile requires Node.js `^20.19.0` or `>=22.12.0`; therefore, the workflow's configured runtime is incompatible with the current Vite version. Deployment was not validated. The `main` default branch has no app source, package manifest, or deployment workflow.
