# HonestBite

Mobile app for discovering restaurants and sharing honest reviews, built with Ionic and Angular. The interface is in Portuguese. The backend is in [HonestBiteAPI](https://github.com/Epyke/HonestBiteAPI).

<p align="center"><img src="docs/screenshots/demo.gif" width="280" alt="HonestBite demo"></p>

## Features

- Home feed with the most popular restaurants and category filters
- Search by name or by category
- Restaurant page with rating, average price, opening hours, menu photos and reviews
- Star rating and comment form
- Favourites list
- Registration, login and profile
- Form for adding a restaurant, with cover, menus and a custom weekly schedule
- Skeleton loading and pull to refresh

## Screenshots

| Home | Search | Restaurant | Review |
| :-: | :-: | :-: | :-: |
| <img src="docs/screenshots/home.png" width="200" alt="Home"> | <img src="docs/screenshots/search.png" width="200" alt="Search"> | <img src="docs/screenshots/detail.png" width="200" alt="Restaurant details"> | <img src="docs/screenshots/review.png" width="200" alt="Review form"> |

| Login | Favourites | Profile | Add restaurant |
| :-: | :-: | :-: | :-: |
| <img src="docs/screenshots/login.png" width="200" alt="Login"> | <img src="docs/screenshots/favorites.png" width="200" alt="Favourites"> | <img src="docs/screenshots/profile.png" width="200" alt="Profile"> | <img src="docs/screenshots/add-restaurant.png" width="200" alt="Add restaurant"> |

*Screenshots use demo data and illustrated covers.*

## Tech stack

Ionic 8 · Angular 20 (standalone components) · TypeScript · Capacitor 8 · RxJS · Swiper

## Getting started

Requires Node.js 22.

```bash
git clone https://github.com/Epyke/HonestBite.git
cd HonestBite
npm ci
npx ng serve --port 8100
```

Open `http://localhost:8100`. In development, `/api` requests go through `proxy.conf.json`. To use a local backend, change its `target` to `http://localhost:8080`.

### Android

```bash
npx ng build
npx cap add android   # first time only
npx cap sync android
npx cap open android
```

## Project structure

```
src/app
├── pages/        login, register, tabs, restaurant details, add restaurant
├── components/   restaurant card, review card, modals, skeletons, toolbar
├── services/     API access and session handling (JWT interceptor)
└── models/       TypeScript interfaces
```
