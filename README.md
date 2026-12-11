# KidReady: family routine app for kids

A Flutter app that turns a child's school routine into a game: schedule, tasks, rewards and collectible mascots, shared by the whole family. Live in the App Store and Google Play. This repository is a product and architecture overview; the source code is private.

**Live:** [kidready.com.ua](https://kidready.com.ua) · App Store · Google Play

## Product

- Command center for parents: schedule, calendar, tasks per child
- Rewards shop and collectible mascots ("Rediky") that kids earn by finishing tasks
- Family invites: children join with an invite code, no email or password needed
- Ukrainian and English

## Architecture

- **App:** Flutter and Dart, one codebase for iOS and Android
- **Data:** Cloud Firestore with real-time streams for families, tasks, rewards, schedule and calendar
- **Auth:** Firebase Auth with email, Google and Apple; anonymous auth for children
- **Push:** own notification server (Node.js, Firebase Admin, Docker) instead of paid cloud functions, plus local reminders
- **Quality:** Crashlytics, in-app account deletion for App Store rules

## Screenshots

<img src="screenshots/01.jpg" width="180"> <img src="screenshots/02.jpg" width="180"> <img src="screenshots/03.jpg" width="180"> <img src="screenshots/04.jpg" width="180"> <img src="screenshots/05.jpg" width="180">

---

More projects: [github.com/Danylyuk](https://github.com/Danylyuk)
