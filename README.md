# Wanderlust

An Airbnb-style web app for listing places to stay. Anyone can browse the listings. Once you sign up, you can add your own place with a photo, edit or delete it, and leave star ratings and reviews.

**Coded entirely by hand.** I wrote every line of this app myself, without AI-generated code, while following a full-stack web development course. The goal was to really understand how routing, authentication, databases and image uploads work together.

**Live site:** https://major-project-ih9d.onrender.com/listings

*It runs on a free plan, so the first load can take about a minute.*

![Wanderlust home page with a grid of listings](docs/images/home.jpg)

## Features

- **Listings**: create, view, edit and delete places to stay, with photos stored on Cloudinary
- **Accounts**: sign up, log in and log out, with passwords hashed by Passport
- **Permissions**: only the owner can edit or delete a listing, and only the author can delete a review
- **Reviews**: a star rating from 1 to 5 with a comment
- **Maps**: a new listing's location is turned into coordinates with Mapbox and shown on a map
- **Validation**: forms are checked in the browser and again on the server with Joi

| Listing page | Reviews |
| --- | --- |
| ![A listing with its photo, owner, description and price](docs/images/listing.jpg) | ![Review form and star ratings](docs/images/reviews.png) |

![Form for adding a new listing](docs/images/new-listing.png)

*Screenshots use the sample listings and demo accounts.*

## Tech stack

- **Backend:** Node.js, Express 5, MongoDB with Mongoose
- **Frontend:** EJS templates, Bootstrap 5, CSS and JavaScript
- **Login and sessions:** Passport, with sessions stored in MongoDB
- **Services:** Cloudinary for images, Mapbox for maps, MongoDB Atlas for the database, Render for hosting

## Project structure

The code follows the MVC pattern:

```
app.js          server setup, sessions and login
models/         listing, review and user schemas
controllers/    what each route does
routes/         URLs for listings, reviews and users
views/          EJS pages
middleware.js   login, ownership and validation checks
schema.js       Joi validation rules
```

## Running it locally

You need Node.js 22, a MongoDB database, and free [Cloudinary](https://cloudinary.com) and [Mapbox](https://www.mapbox.com) accounts.

```bash
git clone https://github.com/pranathi6093/wanderlust.git
cd wanderlust
npm install
```

Create a file named `.env` with your own values:

```
ATLASDB_URL=mongodb://127.0.0.1:27017/wanderlust
SECRET=any-long-random-text
CLOUD_NAME=your-cloudinary-cloud-name
CLOUD_API_KEY=your-cloudinary-api-key
CLOUD_API_SECRET=your-cloudinary-api-secret
MAP_TOKEN=your-mapbox-public-token
```

Start the server and open http://localhost:8080/listings:

```bash
node app.js
```

A new database starts empty, so sign up and add a listing to see it on the home page.

## Limitations

- The search box and category icons are part of the design and don't filter listings yet.
- There is no booking or payment.
- Changing a listing's location doesn't move its pin on the map.
- The sample data script in `init/` was written before maps were added, so it needs coordinates before it will run.

## Next steps

- Make search and the category filters work
- Update the map when a location is edited
- Add bookings with dates
