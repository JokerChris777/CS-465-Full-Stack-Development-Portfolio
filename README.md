# CS-465-Full-Stack-Development-Portfolio
## October 2026 - December 2026 SNHU CS-465 Full Stack Development Portfolio
# From Chirstopher Passerini

## Travlr Getaways – Full Stack Web Application (MEAN Stack)

## Project Overview

Travlr Getaways is a full stack web application built using the MEAN stack (MongoDB, Express.js, Angular, and Node.js). The platform serves two distinct audiences: a public-facing customer portal for browsing travel packages, news, and rooms, and a secure administrative Single-Page Application (SPA) that allows authorized staff to create, read, update, and delete (CRUD) travel listings in real time.

## Architecture

Frontend Development Comparison: Express HTML, JavaScript, and Angular SPA

Throughout this project, I implemented two different frontend approaches to serve distinct user needs:
* Server-Side Rendering (Express HTML / Handlebars): For the customer-facing site, I used Express with Handlebars (.hbs) templates and standard JavaScript. In this traditional architecture, the server compiles HTML views with data before sending the complete page to the browser. While this approach is fast for initial page loads and search engine optimization (SEO), navigating between pages requires full-page reloads from the server.
* Single-Page Application (Angular & TypeScript/JavaScript): For the administrative dashboard, I built a client-side SPA using Angular. Rather than reloading entire HTML pages on every action, Angular dynamically updates the Document Object Model (DOM) in the browser by fetching only raw data from the backend API. This provides a smoother, desktop-like user experience when administrators are rapidly adding, editing, or deleting trips.

## Why a NoSQL MongoDB Database?

The backend utilizes MongoDB, a document-oriented NoSQL database, alongside Mongoose for schema modeling. Unlike traditional relational databases (SQL) that enforce rigid tables and complex joins, MongoDB stores data in flexible, JSON-like BSON documents. This made it ideal for a MEAN stack application because data objects remain in a consistent format from the database all the way to the Angular frontend. Additionally, MongoDB’s schema flexibility allows travel packages to easily scale or incorporate new attributes (such as varying resort amenities or pricing tiers) without requiring disruptive database migrations.

## Functionality

JSON vs. JavaScript and Full Stack Integration

While JavaScript is a full-featured programming language capable of executing logic, manipulating the DOM, and handling asynchronous events, JSON (JavaScript Object Notation) is a lightweight, language-independent data-interchange format used strictly to store and transport data as key-value pairs.

JSON acts as the universal bridge tying the entire stack together:

1. Database to Backend: MongoDB stores records in BSON, which Express and Mongoose convert into standard JavaScript objects and serialize into JSON strings.
2. Backend to Frontend: When the Angular SPA makes an HTTP request to a RESTful API endpoint, the Express server responds with a JSON payload.
3. Frontend Rendering: Angular parses that JSON back into TypeScript/JavaScript objects to dynamically bind and display trip details in the UI.

## Refactoring and Reusable UI Components

During development, I refactored the codebase several times to eliminate redundancy and improve maintainability:
* Data & Template Refactoring: Early iterations relied on hardcoded HTML and static JSON files. I refactored the customer site to pull live records directly from MongoDB via Mongoose controllers, separating business logic from presentation views.
* Routing & Authentication Refactoring: As the API grew, I modularized Express routes and extracted authentication logic into reusable middleware functions to protect administrative endpoints cleanly.
* Benefits of Reusable UI Components: Building the admin portal with modular Angular components (such as a dedicated TripCardComponent and shared form components) allowed me to write UI logic once and reuse it across multiple views. This reduced code duplication, enforced a consistent look and feel, and made debugging or updating features significantly faster because changes only needed to be made in a single component.

## Testing

HTTP Methods, API Endpoints, and Security Layers

Building a reliable RESTful API required verifying that specific HTTP methods (GET, POST, PUT, DELETE) mapped accurately to corresponding API endpoints (e.g., /api/trips and /api/trips/:tripCode) and returned appropriate HTTP status codes (200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found).

Using tools like Postman, I tested both public read operations (GET) and protected write operations (POST, PUT, DELETE). Introducing security layers—specifically password hashing/salting via Node's crypto module, Passport.js authentication, and JSON Web Tokens (JWT)—added complexity to API testing:
* Unauthenticated requests to protected POST, PUT, or DELETE routes had to be verified to fail cleanly with 401 Unauthorized responses.
* To test successful admin operations in Postman, I first had to send valid credentials to the /api/login endpoint, capture the generated JWT from the response, and attach it as a Bearer token in the Authorization header of subsequent requests. This confirmed that middleware properly validated token signatures and expiration times before allowing database modifications.

## Reflection

Professional Growth and Marketable Skills

Completing this course has directly prepared me for a career in software engineering by moving me beyond isolated coding exercises into full-lifecycle application architecture. Building a production-style MEAN stack application taught me how individual technologies communicate across the network boundary—from database modeling and REST API design to asynchronous frontend state management and token-based security.

Key technical skills I developed and strengthened during this project include:
* Full Stack JavaScript/TypeScript Architecture: Building end-to-end features using Node.js, Express, Angular, and MongoDB.
* RESTful API Design & Testing: Structuring clean CRUD endpoints, handling asynchronous promises/observables, and validating payloads using Postman.
* Authentication & Web Security: Implementing secure login flows, cryptographic password salting/hashing, and JWT-based route protection.
* Version Control & Refactoring: Managing iterative development milestones in Git while continuously refactoring code into clean, modular, and maintainable components.

These skills make me a stronger, more versatile candidate because I can now contribute across the entire stack, troubleshoot integration bottlenecks between client and server, and build secure, scalable web applications.
