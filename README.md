# Wisdom Pocket

A daily quote app where every quote is written out in animated handwriting, letter by letter, as you watch.

Flutter app for iOS and Android, with a small FastAPI backend.

## The app

- **Animated handwriting.** A custom painter draws each quote stroke by stroke, with handwriting rules for letter joins and spacing (`lib/handwriting`, `lib/widgets/handwriting_quote_painter.dart`).
- **Pocket.** Pull a quote out of your pocket and keep the ones you like. Favorites and streaks are stored locally with Hive.
- **Premium.** RevenueCat subscriptions, with a mock mode for local development.
- **Feature flags.** Share-to-unlock, referral flow and confetti are switchable from `.env`.

## The backend

`backend/` is a FastAPI service with:

- daily and random quote endpoints, with a premium-only random mode
- JWT auth, favorites, and a GDPR delete endpoint that removes a user and their data
- Redis-backed rate limiting
- RevenueCat receipt validation
- Prometheus metrics and Sentry

## Run it

```bash
# app
flutter pub get
flutter run

# backend
cd backend
cp ../.env.example ../.env   # fill in the values
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Tests

```bash
cd backend && python -m pytest -q tests
```

The API tests swap Redis for an in-memory stub, so they run without any services. CI runs them on every change under `backend/`.
