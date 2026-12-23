# VidTube

The start of a backend for a video-sharing site like YouTube, written to learn Express and
MongoDB. The user accounts API is written. The video, comment, like, playlist, tweet and
subscription parts only have database models so far.

**Status:** unfinished, and signing in doesn't work yet. Don't use it with real passwords.

## Known problems

- **Passwords are saved as plain text, and signing in always fails.** The save hook in
  `src/models/user.models.js` doesn't wait for bcrypt, so the hash is never stored.
- **The signed-in routes would refuse every token.** `src/middlewares/auth.middlewares.js`
  looks for a field called `id`, but the tokens carry `_id`. It also checks them with
  `JWT_SECRET`, while they're signed with `ACCESS_TOKEN_SECRET`.
- **Watch history would still fail after that.** `src/controllers/user.controllers.js` uses
  `mongoose` there without importing it.

## Tech stack

Node.js, Express 5, MongoDB with Mongoose, JSON Web Tokens, Multer for uploads and Cloudinary
for storing images.

## API

All paths start with `/api/v1`.

| Method | Path | What it's for |
| --- | --- | --- |
| GET | `/healthcheck` | Checks the server is up |
| POST | `/user/register` | Creates an account, with an avatar and an optional cover image |
| POST | `/user/login`, `/user/logout` | Signs in and out |
| POST | `/user/refresh-token` | Swaps a refresh token for a new access token |
| POST | `/user/change-password` | Changes the password |
| GET | `/user/current-user` | Returns the signed-in user |
| GET | `/user/c/:username` | Returns a channel's profile and subscriber counts |
| GET | `/user/history` | Returns the watch history |
| PATCH | `/user/update-account`, `/user/avatar`, `/user/cover-image` | Updates the account |

## Run it

You need MongoDB and a Cloudinary account.

```bash
npm install
```

Uploads are written to a folder that isn't in the repo, so create it:

```bash
mkdir -p public/temp
```

Create `.env`:

```bash
PORT=3001
CORS_ORIGIN=http://localhost:5173
MONGODB_URI=mongodb://localhost:27017
ACCESS_TOKEN_SECRET=same_long_random_string
REFRESH_TOKEN_SECRET=another_long_random_string
JWT_SECRET=same_long_random_string
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
```

Use one random string for both `ACCESS_TOKEN_SECRET` and `JWT_SECRET`, and a different one
for `REFRESH_TOKEN_SECRET`.

Start it, then open http://localhost:3001/api/v1/healthcheck:

```bash
npm run dev
```
