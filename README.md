# CS465
Repository for SNHU Class CS-465 (Full Stack Development I)

## Architecture

The customer site started as static HTML, which I refactored into Express routes that render Handlebars templates on the server. Each request returns finished HTML, so pages load quickly and the browser does little work. JavaScript runs throughout: Node and Express on the server, and Angular in the browser. The admin side is an Angular single-page application (SPA). It loads once and updates the page with data from the API without reloading, which feels more like a desktop app but adds client-side complexity and a build step. MongoDB suits the backend because each trip is already a JSON-like document. Mongoose maps it to a schema that Express can send straight to the client, and the data model can grow without migrations, as it did when user accounts were added.

## Functionality

JavaScript is a programming language. JSON is a text-only data format that borrows JavaScript's object syntax but has no functions or comments, so almost any language can read it. JSON connects every layer of this project: the database was seeded from `trips.json`, Express returns results with `res.json()`, and both the Handlebars site and the Angular app consume the same `/api/trips` response. Key refactors included turning static pages into templates with shared partials, moving trip data from a JSON file to MongoDB behind a REST API, splitting the trip card into its own reusable `TripCard` component, and centralizing HTTP calls in one `TripData` service with an interceptor that attaches the login token. Reusable components mean a change is made once and new pages can be built from parts that already work.

## Testing

Each endpoint pairs a URL with an HTTP method: `GET` reads trips, `POST` adds a trip or logs in, and `PUT` updates a trip. I tested every endpoint in Postman before connecting it to Angular, checking both the data and the status code. Security added a layer of difficulty. Passwords are stored as salted hashes, login returns a JSON Web Token (JWT), and the add and update routes reject requests without a valid token. Protected tests needed a current token, and CORS had to allow the `Authorization` header. Testing failure cases paid off: sending an altered token exposed a bug where the middleware rejected the request but still let the update run.

## Reflection

This course taught me to build and connect every layer of a working application: database, API, server-rendered site, and SPA. This project is something concrete I can show employers as proof of my Full Stack development capabilities. I can now build REST APIs with Express and Mongoose, Angular apps with components, routing, and forms, and authentication with JWTs. I also learned to debug: the course guide used Angular 17 and I built on Angular 21, so I worked through version differences by reading build errors and documentation instead of copying code.
