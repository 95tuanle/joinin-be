# JoinIn API

The REST API for [JoinIn](https://github.com/95tuanle/joinin-fe), a web app for creating and joining events.

[Live app](https://joinin-fe.vercel.app) · [Frontend repository](https://github.com/95tuanle/joinin-fe)

## Features

- Email and password accounts, with passwords hashed by bcrypt
- JWT authentication on every route unless it is marked public
- User and admin roles, with admin-only routes
- Create, update, cancel, join and leave events
- Request validation, including event dates

## Tech stack

- NestJS and TypeScript
- MongoDB with Mongoose
- Passport (local and JWT strategies)
- class-validator, Helmet and Morgan
- Deployed on Render

## Main endpoints

Send the token from `POST /auth/sign-in` as `Authorization: Bearer <token>`.

| Method | Path                    | Description                        |
| ------ | ----------------------- | ---------------------------------- |
| POST   | `/auth/sign-up`         | Create an account (public)         |
| POST   | `/auth/sign-in`         | Get an access token (public)       |
| GET    | `/user`                 | Get the signed-in user             |
| GET    | `/events/upcoming`      | List upcoming events               |
| GET    | `/events/joined`        | List events the user has joined    |
| POST   | `/event`                | Create an event                    |
| GET    | `/event/my`             | List events the user organizes     |
| GET    | `/event/get-by-id/:_id` | Get an event with its participants |
| PATCH  | `/event/:_id`           | Update an event                    |
| DELETE | `/event/:_id`           | Cancel an event                    |
| GET    | `/event/join/:_id`      | Join an event                      |
| GET    | `/event/leave/:_id`     | Leave an event                     |
| GET    | `/admin/users`          | List all users (admin only)        |
| GET    | `/admin/events`         | List all events (admin only)       |

## Run it locally

You need [Bun](https://bun.sh) and a MongoDB database.

1. Install the dependencies:

   ```bash
   bun install
   ```

2. Create `.env`. The API replaces `<password>` and `<database>` in the URI with the values below it:

   ```bash
   MONGODB_URI="mongodb+srv://user:<password>@your-cluster.mongodb.net/<database>"
   MONGODB_PASSWORD=your-password
   MONGODB_DATABASE=joinin
   JWT_SECRET=your-random-secret
   ```

3. Start the API at http://localhost:3000:

   ```bash
   bun run start:dev
   ```
