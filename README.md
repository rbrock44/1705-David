# 1705 David

> This project is to showcase a house (1705 David) to potential renters <br/>
> [Live - 1705 David](https://1705-david.ryan-brock.com/)

![preview](/screenshot/main.png)

---

## Table of Contents

- [What's My Purpose?](#whats-my-purpose)
- [How to Use](#how-to-use)
- [Technologies](#technologies)
- [Getting Started (Local Setup)](#getting-started-local-setup)
  - [Run Locally](#run-locally)
  - [Test](#test)
  - [GitHub Actions](#github-actions)
  - [Build](#build)
  - [Deploy](#deploy)
- [How to Contribute](#how-to-contribute)

---

## What's My Purpose?

This is a prerendered single-page Angular frontend created to showcase a house (1705 David) to potential renters and maybe for them to get in touch

---

## How to Use

- `Listing Header` - Shows the address, a rent/occupied status badge, and a link out to Google Maps for the property
- `Spec Strip` - Price, bed, bath, square footage, and garage listed across a single line
- `What's Included` - List of what comes with the rental (utilities setup, yard, hookups, school district, pet terms)
- `Photo Gallery`
    - Room buttons jump straight to the first photo of that room (Yard, Living Room, Kitchen, Bedrooms, Bathrooms)
    - Arrow buttons on either side of the photo step forward and backward, wrapping around at both ends
- `Interested?`
    - `Currently Occupied` shows when the house is not for rent
    - Otherwise a button with an email mail to link (to me) is shown

Screenshot:

---

## Technologies

- Framework: `Angular 22`
- Language: `TypeScript 6`
- Testing: `Karma 6`
- Runtime: `Node 24`
- Deployment: `GitHub Pages`

---

## Getting Started (Local Setup)

- Install [Node](https://nodejs.org/en) 24 (pinned in `.nvmrc`)
- Clone the [repo](https://github.com/rbrock44/1705-David)

### Run Locally

```
npm install
npm start
```

Opens at `http://localhost:4200`.

### Test

```
npm test
```

Unit tests run with Karma.

### GitHub Actions

- `deploy.yml`
    - Trigger: push to `master`
    - Steps: installs dependencies, runs unit tests (`ng test --watch=false --browsers=ChromeHeadless`), builds with `npm run deploy`, adds the `CNAME`, publishes `dist/1705-david/browser` to GitHub Pages

### Build

```
npm run build
```

Output goes to `dist/1705-david/`.

### Deploy

Pushing to `master` deploys through GitHub Actions. `npm run prod` builds and publishes from your machine with `gh-pages`, but CI is the normal path.

---

## How to Contribute

Found a typo or a small, obvious fix? Open a PR directly.
Want to change behavior or add something bigger? Open an issue first so we can talk it through before you put in the work.
