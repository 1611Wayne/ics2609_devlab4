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