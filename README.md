# URL Shortener

A backend service for creating short URLs, tracking clicks by campaign, and emailing users a daily report. Built with Node.js, TypeScript and Express.

## Features

- Sign in with Google or Discord (OAuth2), with JWT access and refresh tokens
- Create, update, list and delete short URLs
- Create tracking links for a short URL using a UTM source and campaign
- Record clicks asynchronously through Kafka, so redirects don't wait for them to be processed
- Email users a daily summary of clicks per URL and campaign

## Tech stack

| Purpose | Technology |
|---|---|
| Runtime and framework | Node.js, TypeScript, Express |
| Users, logins, short URLs | PostgreSQL with TypeORM |
| Click events, tracking URLs | MongoDB with Mongoose |
| Caching and token blacklist | Redis (ioredis) |
| Events | Kafka (KafkaJS) |
| Auth | Passport, JSON Web Tokens (RS256) |
| Validation, logging, email | Zod, Winston, Nodemailer |

## How it works

**Creating a short URL.** The service hashes a random salt, the current time and the original URL with SHA-256, then encodes part of the hash in base62 to get a code of up to 8 characters. The code has a unique constraint in PostgreSQL, and a failed insert is retried with a new code up to 5 times.

**Redirecting.** The original URL is looked up in Redis first, then in PostgreSQL if it isn't cached. Cached entries last an hour from their last use and are removed when the URL is updated or deleted. Each redirect also publishes a click event to Kafka.

**Tracking clicks.** A Kafka consumer matches each click to its tracking URL and stores it in MongoDB.

**Daily report.** A cron job runs at midnight, groups the last 24 hours of clicks by URL and campaign, and publishes one email event for each user whose links were clicked. A second Kafka consumer sends the emails.

**Logging out.** The access token's hash is stored in Redis for an hour, which is the token's lifetime, so it can't be used again. The provider's refresh token is also revoked.

## Project structure

```
src/
  boot/         Connections to PostgreSQL, MongoDB, Redis, Kafka and email
  controllers/  Request handlers and Zod validators
  services/     Business logic, including the Google and Discord strategies
  dao/          Database queries (sql/ and mongo/)
  entities/     TypeORM entities and Mongoose schemas
  kafka/        Producer and consumers
  cron/         Scheduled jobs
  middleware/   JWT authentication
  routes/       API routes
```

## Getting started

You need Node.js, PostgreSQL, MongoDB, Redis and a Kafka broker that accepts SASL/PLAIN logins. You also need OAuth apps for Google and Discord.

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/Panduranga-Nayak/url-shortener.git
   cd url-shortener
   npm install
   ```

2. Generate a key pair for signing JWTs. This replaces the `public.pem` in the repo:

   ```bash
   openssl genrsa -out private.pem 2048
   openssl rsa -in private.pem -pubout -out public.pem
   ```

3. Create a `.env` file in the project root:

   ```env
   PORT=8000
   URL_DOMAIN=http://localhost:8000
   SHORT_URL_DOMAIN=api/short-url

   # PostgreSQL. SYNCHRONIZE=true creates the tables; use it for local development only
   DB_TYPE=postgres
   HOST=localhost
   DBPORT=5432
   USERNAME=
   PASSWORD=
   DATABASE=
   SYNCHRONIZE=true
   LOGGING=false

   # MongoDB. A username and password are required; the user must be in the admin database
   MONGO_HOST=localhost
   MONGO_PORT=27017
   MONGO_DB=
   MONGO_USER=
   MONGO_PASS=

   # Redis
   REDIS_HOST=localhost
   REDIS_PORT=6379
   REDIS_USERNAME=
   REDIS_PASSWORD=
   REDIS_DB=0

   # Kafka
   KAFKA_CLIENT_ID=url-shortener
   KAFKA_BROKER=
   KAFKA_SSL=true
   KAFKA_API_KEY=
   KAFKA_API_SECRET=

   # Google OAuth
   GOOGLE_CLIENT_ID=
   GOOGLE_CLIENT_SECRET=
   GOOGLE_REDIRECT_URI=http://localhost:8000/api/user/google/redirect
   GOOGLE_REFRESH_TOKEN_URL=https://oauth2.googleapis.com/token
   GOOGLE_INVALIDATE_TOKEN_URL=https://oauth2.googleapis.com/revoke

   # Discord OAuth
   DISCORD_CLIENT_ID=
   DISCORD_CLIENT_SECRET=
   DISCORD_REDIRECT_URI=http://localhost:8000/api/user/discord/redirect
   DISCORD_REFRESH_TOKEN_URL=https://discord.com/api/oauth2/token
   DISCORD_INVALIDATE_TOKEN_URL=https://discord.com/api/oauth2/token/revoke

   # Email
   EMAIL_PROVIDER=gmail
   EMAIL_USER=
   EMAIL_PASSWORD=
   ```

   Variables already set in your system take priority over `.env`. Windows and some Linux desktops set `USERNAME`, so if PostgreSQL rejects the login, override it when you start the server.

4. Create the Kafka topics `click-events` and `email-events`.

5. Start the server:

   ```bash
   npm run dev
   ```

6. Once the tables exist, add the login providers to PostgreSQL:

   ```sql
   INSERT INTO auth_providers (name) VALUES ('google'), ('discord');
   ```

To sign in, open `http://localhost:8000/api/user/google` or `http://localhost:8000/api/user/discord` in a browser. The response contains your access and refresh tokens.

## API

Endpoints marked **Yes** need an `Authorization: Bearer <accessToken>` header.

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/user/google` | No | Sign in with Google |
| GET | `/api/user/discord` | No | Sign in with Discord |
| POST | `/api/auth/refresh` | No | Get new tokens; needs a `refreshtoken: Bearer <refreshToken>` header |
| POST | `/api/auth/logout` | Yes | Log out; also needs the `refreshtoken` header |
| GET | `/api/short-url?shortUrl=<code>` | No | Redirect to the original URL |
| POST | `/api/short-url` | Yes | Create a short URL |
| POST | `/api/short-url/fetchUrls` | Yes | List your short URLs, with pagination |
| PATCH | `/api/short-url/update` | Yes | Change the original URL |
| POST | `/api/short-url/delete` | Yes | Delete a short URL and its tracking URLs |
| POST | `/api/tracking-url/create` | Yes | Create a tracking URL |
| PATCH | `/api/tracking-url/update` | Yes | Change the source or campaign |
| POST | `/api/tracking-url/delete` | Yes | Delete a tracking URL |

Create a short URL:

```bash
curl -X POST http://localhost:8000/api/short-url \
  -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" \
  -d '{"originalUrl": "https://example.com/some/long/path"}'
```

Create a tracking URL for it:

```bash
curl -X POST http://localhost:8000/api/tracking-url/create \
  -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" \
  -d '{"shortUrlId": "<id>", "utmSource": "linkedin", "utmCampaign": "launch"}'
```
