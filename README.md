# Lab Auth API

A lightweight authentication API built with Node.js, Express, and MySQL.  
It demonstrates a typical user authentication flow including signup, login, profile access, and token revocation.

---

## Overview

This project was created as a learning exercise in building secure, token-based authentication.  
It shows how a RESTful backend can:

- Register new users and store their credentials securely.
- Issue JSON Web Tokens (JWTs) on login.
- Protect routes so only authenticated users can access them.
- Revoke tokens to handle logout.

The stack uses **Express.js** for HTTP routing and **MySQL** for persistence.  
It’s designed to be easy to set up and test with tools like Postman.

---

## Setup

Make sure you have Node.js and MySQL running locally (for example through XAMPP).  
Clone or download the repository and install dependencies with `npm install`.

Create a MySQL database (for example `lab_auth`) and run the SQL schema provided in the `sql` section of this repo to create the required tables.  
Add your database credentials and JWT secret to a `.env` file (host, user, password, database name, JWT secret).

Start the server with `npm run dev`. By default it will listen on `http://localhost:3000/api`.

---

## How to run

Once the server is running you can interact with it using any HTTP client.  
Postman works well for testing because you can define an environment with a base URL (e.g. `http://localhost:3000/api`) and save variables such as a token.

Typical flow:

1. **Signup** – create a new user account by sending email, password, and other details to `/auth/signup`.
2. **Login** – authenticate with your credentials at `/auth/login` and receive a JWT token.
3. **Access protected routes** – include the token as a Bearer token in the `Authorization` header to access endpoints like `/profile`.
4. **Logout** – send a request to `/auth/logout` with the token; the token will be revoked and further use will fail.

This mirrors how most modern APIs handle authentication.

---

## Endpoints

The API was built to respond to a small set of routes.  
A health check endpoint was included so that the server and database status could be verified.  
Signup and login endpoints were provided to handle registration and authentication.  
A profile endpoint was protected by JWT and would only return data when a valid token was supplied.  
A logout endpoint revoked tokens to simulate the act of logging out.


# Lab Authentication with JOINs

This project demonstrates various SQL JOIN operations and authentication in a Node.js REST API.

## SQL JOIN Types Explained

1. **INNER JOIN** - Returns only the matching rows from both tables. Example: Users with their assigned roles where both user and role records exist.

2. **LEFT JOIN** - Returns all rows from the left table and matching rows from the right table. Example: All users with their profiles (even users without profiles).

3. **RIGHT JOIN** - Returns all rows from the right table and matching rows from the left table. Example: All roles with their assigned users (even roles without users).

4. **FULL OUTER JOIN** - Returns all rows when there's a match in either left or right table. Example: All users and profiles, showing both users without profiles and profiles without users.

5. **CROSS JOIN** - Returns the Cartesian product of both tables (all possible combinations). Example: All possible combinations of users and roles.

6. **SELF JOIN** - Joins a table with itself. Example: User referral system showing referrer and referred user relationships.

## API Endpoints (/api/reports/*)

All endpoints require authentication (Bearer token).

1. `GET /users-with-roles`
   - Purpose: Lists all users with their assigned roles using INNER JOIN
   - Returns: User IDs, emails, and role names

2. `GET /users-with-profiles`
   - Purpose: Shows all users and their profile information using LEFT JOIN
   - Returns: User details with profile data (phone, city, country)

3. `GET /roles-right-join`
   - Purpose: Displays all roles and their assigned users using RIGHT JOIN
   - Returns: Role names with associated user details

4. `GET /profiles-full-outer`
   - Purpose: Shows all users and profiles using FULL OUTER JOIN simulation
   - Returns: Complete list of users and profiles, including unmatched records

5. `GET /user-role-combos`
   - Purpose: Generates all possible user-role combinations using CROSS JOIN
   - Returns: Every user paired with every role

6. `GET /referrals`
   - Purpose: Lists user referral relationships using SELF JOIN
   - Returns: Referrer and referred user details with timestamps

7. `GET /latest-login`
   - Purpose: Shows each user's most recent login using subquery and JOIN
   - Returns: User details with their latest login IP and timestamp
