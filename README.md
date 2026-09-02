# 🌍 Wanderlust

Wanderlust is a full-stack **Airbnb-inspired listing platform** built with Node.js, Express, and MongoDB. Users can browse property listings, view them on a map, sign up / log in, create and manage their own listings, and leave reviews — all through a clean, server-rendered EJS interface.

**🔗 Live Demo:** [https://wanderlust-web-5lph.onrender.com/](https://wanderlust-web-5lph.onrender.com/)

> Note: the app is hosted on Render's free tier, so the first request after a period of inactivity may take a few seconds to spin up.

---

## ✨ Features

- User authentication (sign up, log in, log out) using Passport.js
- Create, edit, and delete property listings
- Upload and manage listing images via Cloudinary
- Interactive maps for each listing powered by Mapbox
- Leave and manage reviews on listings
- Flash messages for user feedback (success/error alerts)
- Server-side input validation with Joi
- Session management backed by MongoDB (`connect-mongo`)
- Responsive, server-rendered views using EJS + EJS-Mate layouts

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js (v22.14.0) |
| Framework | Express 5 |
| Database | MongoDB with Mongoose |
| Templating | EJS + ejs-mate + express-ejs-layouts |
| Authentication | Passport.js (`passport-local`, `passport-local-mongoose`) |
| Image Storage | Cloudinary + Multer |
| Maps | Mapbox SDK |
| Validation | Joi |
| Sessions | express-session + connect-mongo |
| Deployment | Render |

---

## 📁 Project Structure

```
Wanderlust/
├── controllers/     # Route logic / business logic
├── init/            # Database seeding / initialization scripts
├── models/          # Mongoose schemas (Listing, Review, User, etc.)
├── public/          # Static assets (CSS, client-side JS, images)
├── routes/          # Express route definitions
├── utils/           # Helper utilities (error handling, wrapAsync, etc.)
├── views/           # EJS templates
├── app.js           # Application entry point
├── cloudConfig.js   # Cloudinary configuration
├── middleware.js     # Custom Express middleware
├── schema.js         # Joi validation schemas
├── package.json
└── .gitignore
```

---

## ⚙️ Prerequisites

Before you begin, make sure you have the following installed/available:

- [Node.js](https://nodejs.org/) (v22.14.0 recommended, matching `engines` in `package.json`)
- [MongoDB](https://www.mongodb.com/) — either a local instance or a [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A [Cloudinary](https://cloudinary.com/) account (for image uploads)
- A [Mapbox](https://www.mapbox.com/) account (for the maps feature)

---

## 🚀 Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root and add the following variables:

```env
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_access_token

ATLASDB_URL=your_mongodb_connection_string

SECRET=your_session_secret
```

### 3. Run the application

Start the server:

```bash
node app.js
```

Or, if you have `nodemon` installed for auto-reloading during development:

```bash
npx nodemon app.js
```

The app will be running at:

```
http://localhost:8080
```

*(Adjust the port to whatever is configured in `app.js` if different.)*

---

## 🌐 Live Access

You can try the deployed version here without any local setup:

👉 **[https://wanderlust-web-5lph.onrender.com/](https://wanderlust-web-5lph.onrender.com/)**

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **ISC License** (as specified in `package.json`).

---

## 👤 Author

**01-taaha**
GitHub: [@01-taaha](https://github.com/01-taaha)
