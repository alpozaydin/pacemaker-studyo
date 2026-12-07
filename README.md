# PaceMaker Stüdyo

Private team tool for PaceMaker Running Club. The page is encrypted and opens only with the team password.

This repo only publishes the site. The app's source lives in a private repo. A workflow
(`.github/workflows/deploy.yml`) publishes changes automatically: the source repo starts it on every push to its `main` (GitHub's schedule is a fallback).
