# FrameRate

FrameRate is a full-stack app for finding movies and TV shows, keeping track of what you're watching, and writing reviews.

I built it around a simple idea. If I find a good trailer, I want to save the title right there. Once I've watched it, I can move it to **Completed**, give it a score, and leave a review without spoiling it for someone else.

[Setup](#running-locally) · [How it works](#how-it-works) · [API](#api-reference) · [Troubleshooting](#troubleshooting)

## What you can do

| Feature | How it works |
| --- | --- |
| Discover | Browse movies and TV shows, search for a title or person, and explore cast members' other work. |
| Advanced search | Filter movies by genre, release year and minimum rating. Sort by popularity, rating, release date or revenue. |
| Title pages | Check the cast, crew, trailers, similar titles and streaming providers where available. |
| Reels | Scroll through YouTube trailers, filter by genre or media type, and save a title directly from the feed. |
| My List | Move movies and shows between **Watch Later**, **Watching**, **Completed** and **Dropped**. |
| Ratings and reviews | Rate a title from 1 to 10, write a review, hide spoilers and vote on other reviews. |

You can browse and read reviews without an account. Sign in to use Reels, manage your list, rate titles or post and vote on reviews. FrameRate plays trailers and shows where to watch a title. It doesn't host full movies or episodes.

## Running locally

### 1. Get the prerequisites

- [Node.js](https://nodejs.org/) and npm. I tested the setup with Node.js 22.19.0 and npm 10.9.3.
- A running [MongoDB Community](https://www.mongodb.com/try/download/community) instance or a [MongoDB Atlas](https://www.mongodb.com/atlas) cluster.
- A [TMDB API key](https://www.themoviedb.org/settings/api). Choose the **API Key (v3 auth)** value. The app sends it as an `api_key` query parameter, so a read access token won't work here.

### 2. Clone and install

```sh
git clone https://github.com/ikjhgkunal-del/FrameRate.git
cd FrameRate
npm ci --prefix backend
npm ci --prefix projectWork
```

The two folders have separate package files and lockfiles. Run the commands above from the repository root.

### 3. Configure the API

Copy [backend/.env.example](backend/.env.example) to `backend/.env`. For local MongoDB, use these values and replace both placeholders.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/framerate
JWT_SECRET=replace_with_a_random_secret
TMDB_API_KEY=replace_with_your_tmdb_v3_key
HOST=127.0.0.1
PORT=5000
CORS_ORIGIN=http://localhost:5173
```

Generate a random value for `JWT_SECRET` and paste the output into the file.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

For Atlas, replace `MONGO_URI` with your cluster's connection string, including the database name. Make sure your database user has read and write access and your IP is on the cluster's access list. You don't need to import a movie dataset or seed the database.

### 4. Configure the frontend

Copy [projectWork/.env.example](projectWork/.env.example) to `projectWork/.env` and set both values.

```dotenv
VITE_TMDB_API_KEY=replace_with_your_tmdb_v3_key
VITE_API_URL=http://localhost:5000
```

Use the same TMDB key in both files. The browser fetches the catalogue directly, while the Express server builds the Reels feed. Keep `VITE_API_URL` free of a trailing slash or `/api` because the frontend adds the route itself.

> Keep both `.env` files out of Git. Vite includes `VITE_*` values in the browser bundle, so the frontend TMDB key is visible to visitors. Keep the database URI and JWT secret in the backend only.

### 5. Start both servers

Open two terminals in the repository root.

**Terminal 1 — Express API**

```sh
cd backend
npm run dev
```

Wait for `MongoDB Connected Successfully!`. Open [the health endpoint](http://localhost:5000/api/health) to check that Express responds. It returns a status and timestamp even if MongoDB hasn't connected yet.

**Terminal 2 — React app**

```sh
cd projectWork
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Restart the relevant server after changing an environment file.

### 6. Try it out

1. Search for a movie and open its details page. A poster and cast list confirm the browser can reach TMDB.
2. Create an account, sign in and add the movie to **Watch Later**.
3. Open **My List**, change the status to **Watching** and reload the page. The new status should persist.
4. Rate the movie and post a review with the spoiler option selected. Check that the review text stays hidden until revealed.
5. Open **Reels** and save a second title from a trailer. Check that it appears in **My List**.

## How it works

The frontend uses **React 19**, **React Router**, **Vite** and CSS. The backend uses **Node.js**, **Express 5** and **Mongoose** with **MongoDB**.

```text
projectWork/                   React frontend
  src/pages/                   Browse, details, Reels, My List and account screens
  src/components/              Shared navigation, cards and layout
  src/context/AuthContext.jsx  Sign-in state, watchlist and notifications
  src/config.js                Backend URL
backend/                       Express API
  server.js                    MongoDB connection, CORS and route registration
  middleware/verifyToken.js    Checks the JWT and loads the current user
  models/                      User, Rating and Review schemas
  routes/                      Auth, watchlist, ratings, reviews and Reels
```

**Catalogue and watchlist.** TMDB supplies titles, images, credits and provider data. MongoDB stores each user's list with the TMDB ID, media type, status and date added. A movie and a TV show can share the same numeric ID, so FrameRate uses both the ID and media type to identify a title.

**Ratings and reviews.** A quick rating and a written review are stored separately. Each user can have one of each per title. Submitting another rating or review updates the existing record. A review has its own score, spoiler flag and votes.

**Reels.** The server samples TMDB lists or genre results, checks up to 20 titles for YouTube trailers and returns up to 10 clips. Each request samples again, so titles can repeat.

**Accounts.** Passwords are hashed with bcryptjs. Login returns a JWT that expires after five days. The frontend stores the token and user details in local storage and sends the token with protected requests.

## API reference

The local API base is `http://localhost:5000/api`. Send JSON request bodies and include `Authorization: Bearer <token>` for signed-in requests. The login response contains the token.

| Method | Path relative to `/api` | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/health` | Public | Check the HTTP server |
| POST | `/auth/register` | Public | Create an account with username, email and password |
| POST | `/auth/login` | Public | Sign in with email and password |
| GET | `/list`, `/list/status/:status` | Signed in | Get the full list or one category |
| POST | `/list/add`, `/list/remove` | Signed in | Add, change status or remove a title |
| GET | `/ratings/:mediaType/:movieId` | Public | Get the average, count and score distribution |
| GET | `/ratings/user/:mediaType/:movieId` | Signed in | Get your score |
| POST | `/ratings` | Signed in | Save a score from 1 to 10 |
| GET | `/reviews/:mediaType/:movieId` | Public | Read reviews sorted by `newest`, `highest`, `lowest` or `helpful` using `?sort=` |
| POST | `/reviews` | Signed in | Save a review of up to 5,000 characters |
| POST | `/reviews/:id/vote` | Signed in | Set `voteType` to `up` or `down` |
| DELETE | `/reviews/:id` | Signed in | Delete your review |
| GET | `/reels` | Signed in | Request a trailer batch with optional `type`, `genre` and `batch` parameters |

For example, send this body to `POST /api/list/add` to save a movie. Send it again with a different status to move the same entry.

```json
{
  "movieId": 550,
  "mediaType": "movie",
  "status": "watch_later"
}
```

Use `movie` or `tv` for `mediaType`. The four status values are `watch_later`, `watching`, `completed` and `dropped`.

## Build and development commands

| Directory | Command | What it does |
| --- | --- | --- |
| `backend` | `npm run dev` | Restart the API on file changes with nodemon |
| `backend` | `npm start` | Run the API with Node.js |
| `projectWork` | `npm run dev` | Start Vite |
| `projectWork` | `npm run lint` | Check frontend code with ESLint |
| `projectWork` | `npm run build` | Create the static frontend in `projectWork/dist/` |
| `projectWork` | `npm run preview` | Preview the last build locally |

For deployment, set `VITE_API_URL` to the public HTTPS API origin **before building**. Serve `dist/` with a fallback to `index.html` for React Router. Set the backend's `CORS_ORIGIN` to the frontend origin and configure `HOST` and `PORT` for your host.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The catalogue is empty | Check `VITE_TMDB_API_KEY` in `projectWork/.env` and restart Vite. |
| Browsing works but Reels is empty | Sign in and check `TMDB_API_KEY` in `backend/.env`. Some titles have no YouTube trailer. |
| Health returns OK but sign-up hangs | Check the MongoDB connection message, URI and Atlas network settings. |
| The browser reports a CORS error | Match the exact frontend origin, including the port. For dev and preview together, use `CORS_ORIGIN=http://localhost:5173,http://localhost:4173` without spaces. |
| Saved actions stop working after a few days | Sign out and sign back in to get a fresh token. |

## Current limitations

- Advanced movie filters apply when the search box is empty. Entering a title switches to TMDB's text search.
- Streaming availability uses US results first and falls back to India. There is no region selector yet.
- The frontend still has ESLint issues. Neither package includes an automated test suite yet.

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.

Movie and TV data and images come from [TMDB](https://www.themoviedb.org/). Streaming availability comes from [JustWatch](https://www.justwatch.com/) through TMDB. Trailers play through [YouTube](https://www.youtube.com/).
