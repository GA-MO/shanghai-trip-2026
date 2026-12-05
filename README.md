# Shanghai trip, 10–14 Dec 2026

Offline-first itinerary for four nights by Nanjing Road. One static page, no build step. Same shape as the Chengdu trip site.

- `index.html`: the app (plan, flights, guide, edit-on-phone saves)
- `sw.js`: service worker for offline use
- `fonts/`: Outfit and IBM Plex Sans Thai, SIL Open Font License (`fonts/OFL*.txt`)

The booking underneath the plan: China Eastern MU8612 (operated by Shanghai Airlines) lands at Pudong Terminal 1 at 00:15 on 11 Dec. Thai Airways TG665 leaves Pudong Terminal 2 at 17:15 on 14 Dec. The hotel is SK Lusso, Zone G, Shanghai Keji Jingcheng, 668 Beijing East Road, for the nights of 10–13 Dec.

Edits made on the phone (ticked reminders, saved places, your own bank rate) stay in the browser only. The yuan to baht rate refreshes from open.er-api.com at most once a day when online.
