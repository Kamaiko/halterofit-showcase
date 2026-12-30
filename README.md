<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/icon.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/branding/icon-dark.svg" />
  <img src="assets/branding/icon-dark.svg" alt="Halterofit icon" width="130" />
</picture>

<img src=".github/social-preview.png" alt="Halterofit app showcase" width="100%" />

</div>

<br/>

## About

Halterofit is a mobile app for strength training. You plan your week, log your sets at the gym, and see
how your lifts change over the months. If you want more structure, it lays out a Bulk or a Cut week by
week and works out the weights to aim for from the sets you logged.

Built solo, from scratch: a local database, a sync protocol, and numbers computed on the phone rather
than fetched from an API.

## What it does

- **Logging:** a few taps per set, a rest timer between them, and the next weight and reps
  filled in from your last sets.
- **Plans:** answer a few questions and get one, start from a ready-made plan, or arrange your own by
  drag-and-drop. Each muscle's weekly sets are counted as you edit.
- **Bulks and Cuts:** several weeks planned as one block, with each week's weights and reps worked out
  from the last.
- **Progress:** estimated one-rep max, records, and the sets each muscle got, lit on a drawn body.
- **Trophies:** a small scene, rendered in 3D, for the workouts done, the weeks in a row and the blocks
  finished.
- **Offline:** every feature works with no signal, and syncs when a connection returns.

## How it's built

| Layer        | Technology                                                                         |
| ------------ | ---------------------------------------------------------------------------------- |
| **App**      | React Native + Expo (New Architecture, React Compiler), TypeScript strict, Expo Router |
| **Data**     | NitromelonDB (SQLite, WatermelonDB's API) on the device, bidirectional sync to Supabase (Postgres + Auth) |
| **State**    | Zustand, MMKV                                                                      |
| **UI**       | NativeWind, Reanimated, Skia charts, FlashList                                     |
| **Delivery** | pnpm + Turborepo monorepo, EAS Build, Sentry                                       |

## Engineering highlights

- **Offline first, for real:** a full local database with two-way sync and soft deletes, not cached API calls.
- **Written rules, not a black box:** every target comes from rules in the code, so the same history always
  gives the same answer. Before a rule changes, it is replayed on thousands of simulated workouts.
- **Motion on the UI thread:** the home screen's dial, the body and the scenes are drawn with Skia and
  Reanimated, so they keep moving while the app reads its database.
- **Scenes made by code:** the trophies are modelled, lit and rendered by Blender scripts, not bought.

## About this repository

> This is a **showcase repository**: the source code is maintained in a private repository.
>
> <sub>Maintainer note: nothing syncs this page with the app, so it states only what does not drift: no dependency versions, no phase status, no feature that is not shipped.</sub>

I built Halterofit to learn production mobile development by shipping one, and it is still in active
development. For a code walkthrough, a live demo, or a walk through the architecture decisions
behind it, reach out.

**Patrick Patenaude**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patrickpatenaude/)
[![Email](https://img.shields.io/badge/Email-contact@halterofit.ca-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@halterofit.ca)
[![Portfolio](https://img.shields.io/badge/Portfolio-halterofit.ca-0EA5E9?style=for-the-badge&logo=safari&logoColor=white)](https://halterofit.ca)
