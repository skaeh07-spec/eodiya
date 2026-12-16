# 어디야? (Eodiya) · Friend Timetable

**Live app:** https://skaeh07-spec.github.io/eodiya/

A mobile-first web app for university friends to see each other's class schedules at a glance: who is in class right now, where they are, and when everyone is free at the same time.

> 친구가 지금 어디 있는지, 언제 비는지 한눈에 보는 시간표 공유 웹앱

## Features

- **Timetable builder:** add classes by day, time, room, and active weeks, or import them from a calendar (`.ics`) file or pasted text.
- **Share by link:** send your timetable to friends through a link (works with KakaoTalk and the native share sheet). Opening a friend's link adds you to each other's lists.
- **"Where are you now?" view:** shows which friends are in class, where, and until when, plus each person's next class.
- **Common free time:** finds the time slots when you and your friends are all free.
- **Skip for today:** mark a class as skipped so friends know you are not there.
- **Optional live location:** friends can see your location while the app is open, only if you turn it on.
- **Notifications** and **export to calendar** (`.ics`).
- **Installable PWA:** add to the home screen, works offline with a service worker, supports dark mode and profile photos.
- **Backup codes** and Google sign-in to move your data between devices.

## Tech

- Single-file vanilla HTML, CSS, and JavaScript (no framework)
- Firebase Authentication (Google sign-in) and Cloud Firestore for sharing timetables and locations
- Web Notifications API for reminders
- Service worker and Web App Manifest for offline use and home-screen install
- Hosted on GitHub Pages
