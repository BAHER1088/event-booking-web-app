# EVE · Event booking app

EVE lets visitors browse events by category and lets signed-in users reserve tickets and review their bookings. Organizers use an admin dashboard to publish events, update listings and view ticket holders. Built for the Areeb Technology competition.

| Event discovery | Browse by category |
| --- | --- |
| ![Home page with shortcuts to My Bookings and Browse Events](event-home.png) | ![Category filters above two sample event cards with prices and booking buttons](event-catalog.png) |

*The screenshots use sample events and illustrations. The repository ships without a seeded catalog.*

## How booking works

- **Browse.** The [Angular 19 listing](frontend/src/app/components/all-events/all-events.component.ts) requests four events per page. Selecting a category resets the page to one and sends a new query to `GET /api/events`.
- **Reserve.** The [booking controller](backend/controllers/bookingController.ts) looks for a booking with the same user and event. The first reservation creates a reference code. Booking the event again increments the existing ticket count.
- **Manage.** Angular guards restrict the dashboard. [Express routes](backend/Routes/eventRoute.ts) check the JWT and admin role for changes. Multer receives the uploaded image, Sharp writes a 600 × 600 JPEG, and MongoDB stores the event and its image path.

The API uses [i18next](backend/middlwares/i18n.ts) with English and Arabic message files. Express serves images from `backend/uploads/`.

## Run locally

Use Git, Node.js 22, npm and a running MongoDB instance.

```sh
git clone https://github.com/BAHER1088/event-booking-web-app.git
cd event-booking-web-app/backend
npm ci
node -e "require('fs').mkdirSync('uploads/events', {recursive:true})"
```

Create `backend/.env` in the current directory. Choose a random secret for local use and keep the file private.

```dotenv
PORT=3000
DB=mongodb://127.0.0.1:27017/eve
JWT_SECRET_KEY=replace_with_a_random_local_secret
```

Start the API from `backend/`. The explicit port matches the [client configuration](frontend/src/app/services/global.service.ts). Without it, Express defaults to `3010`.

```sh
npx ts-node --files app.ts
```

In a second terminal at the repository root, start Angular.

```sh
cd frontend
npm ci
npm start
```

Open [EVE](http://localhost:4200). With an empty database, [the events endpoint](http://localhost:3000/api/events?limit=4&page=1) returns HTTP 404 with **No more events**. This is the API's empty-list response.

## Try a complete booking

1. Register a test account at [Sign up](http://localhost:4200/signup). New accounts default to `user`.
2. In your own local `eve` database, set that account's `role` to `admin` in the `users` collection. Sign in again to refresh the token.
3. Open [the dashboard](http://localhost:4200/dashboard) and create an event with a name, description, category, date, venue, price and image.
4. Sign in with a second, regular account. Choose **All events**, select the category and book the event. Check [My tickets](http://localhost:4200/my-tickets) for the reservation.
