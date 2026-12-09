# Ra'edat Website Redesign (Backend API)

REST API for the Ra'edat website redesign. It handles authentication, bilingual page content (Arabic / English) that admins can edit and reorder, and the contact-message inbox.

**Frontend repository:** [raedat-perfect](https://github.com/fat7y-1/raedat-perfect)

---

## Tech Stack

Node.js · Express · MongoDB · Mongoose · JWT · bcrypt · CORS · Morgan

## API Endpoints

🔒 = requires a valid JWT (admin)

### Auth `/auth`

| Method | Route | Description |
|---|---|---|
| POST | `/sign-up` | Register a user |
| POST | `/sign-in` | Sign in and receive a JWT |
| GET | `/session` 🔒 | Check the current session |
| PUT | `/update-password/:id` 🔒 | Change password |
| POST | `/create-admin` 🔒 | Create a new admin account |
| GET | `/:id` | Get a user by ID |

### Content `/content`

| Method | Route | Description |
|---|---|---|
| GET | `/` | Get all content |
| GET | `/page/:page` | Get content for one page |
| GET | `/:id` | Get one content block |
| POST | `/` 🔒 | Add a content block |
| PUT | `/reorder` 🔒 | Save a new order of sections (drag and drop) |
| PUT | `/:id` 🔒 | Update a content block |
| DELETE | `/:id` 🔒 | Delete a content block |

Each content block stores its text in **both English and Arabic** (`header` / `headerAr`, `text` / `textAr`), plus an image and a layout type.

### Contact `/contact`

| Method | Route | Description |
|---|---|---|
| POST | `/` | Send a message from the Contact Us form |
| GET | `/` 🔒 | List all messages |
| PUT | `/read/:id` 🔒 | Mark a message as read / unread |
| DELETE | `/:id` 🔒 | Delete a message |

## Getting Started

```bash
git clone https://github.com/fat7y-1/raedat-perfect-backEnd.git
cd raedat-perfect-backEnd
npm install
```

Create a `.env` file:

```
MONGODB_URI=your-mongodb-connection-string
APP_SECRET=your-jwt-secret
SALT_ROUNDS=12
PORT=3000
```

Then run:

```bash
npm run dev
```

## Team

Built in one week (7–14 May 2026) by a team of four: Fathy Soliman, Rehab Mohammed, Intisar Hussain and Fatima BuSharar.
