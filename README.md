# Caught, Darling!

A camp dare game for a girls' weekend away. Everyone plays on her own phone: draw a secret dare, pull it off without anyone working out it's a dare, and call each other out.

**Play:** https://caught-darling.web.app

## How it works

- One person starts a game and gets a four-letter code and a link for the group chat.
- Everyone opens the link and taps her own name. Her dare is stored so that only her phone can read it.
- Tap the deck to draw, save the card to your photos, and tap "I pulled it off!" for a point. The dare is then revealed in the gossip feed.
- Anyone can "Call her out" with a guess. She owns up (and is caught) or denies it.
- Two packs, chosen when the game starts: **Girls Weekend** and **House Party** (mixed crowd, neutral wording). Each has dares for everyone plus Taken and Singles extras.
- Singles mode is per player and swaps relationship dares for singles ones. One swap per card.

## Files

- `public/index.html` is the whole app: one page with no build step, using Firebase Authentication (anonymous guests) and Cloud Firestore.
- `firestore.rules` keeps each girl's dare private to her phone. The publish workflow can't change database rules, so after editing this file, paste it into Firebase > Firestore Database > Rules and click Publish.
- `.github/workflows/deploy.yml` publishes to Firebase Hosting on every push to `main`. It needs a repository secret named `FIREBASE_SERVICE_ACCOUNT` holding a Firebase service account key (Project settings > Service accounts > Generate new private key).

## Firebase setup (once)

1. Hosting: Build > Hosting > Get started.
2. Database: Build > Firestore Database > Create database (production mode), then paste `firestore.rules` into its Rules tab and click Publish.
3. Guests: Build > Authentication > Sign-in method > Anonymous > Enable.
