# Angular Firebase Content Platform

A web app for publishing and managing video content, built with Angular 13 and Firebase.

## Features

- Email/password authentication
- Role-based access for admins and users
- Catalog with detail pages and paginated video lists
- Content creation and editing with image upload
- Firestore and Storage security rules
- Cloud Functions for user management and promo counters

## Tech Stack

Angular, Angular Material, TypeScript, RxJS, Firebase (Authentication, Firestore, Storage, Cloud Functions)

## Getting Started

Requires Node 16.

    npm ci
    npm --prefix functions ci
    npm --prefix functions run build

Start the Firebase emulators:

    npm run local-dev

In a second terminal, start the app:

    npm start

Open http://localhost:4200.
