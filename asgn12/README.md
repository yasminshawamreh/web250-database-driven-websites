# WEB-250 Assignment 12 — Personalized Navigation, Roles, and Member Administration

**Student:** Yasmin Shawamreh

## Project Description

For this assignment, I completed the member administration features of the WNC Birds application. I added role-based authorization, personalized navigation, and the ability for administrators to view, create, update, and delete member accounts.

I completed all seven tutorial steps (T01–T07) while maintaining the supplied project structure. The application uses PHP, MySQL, PDO, Active Record, Composer, and PHP sessions.

## Setup Instructions

1. Place the `asgn12` folder inside the `web250` directory.
2. Start MAMP and make sure Apache and MySQL are running.
3. Use PHP 8.1 or later with the PDO MySQL extension.
4. Run `composer install` inside the `asgn12` folder to install the required dependencies.
5. Copy `.env.example` to `.env` and enter the appropriate database connection settings.
6. Verify the database tables using `sql/reference_schema.sql` as a reference.
7. Register a test member and create a test administrator by updating the appropriate account's role in phpMyAdmin.
8. Open `public/index.php` through the local server.

The actual `.env` file, database credentials, and generated `vendor/` directory were excluded from GitHub.

## Project Structure

| File or directory                   | Purpose                                                       |
| ----------------------------------- | ------------------------------------------------------------- |
| `private/classes/Bird.php`          | Handles bird records and database operations.                 |
| `private/classes/Member.php`        | Handles member records and administration operations.         |
| `private/classes/Database.php`      | Establishes the PDO database connection.                      |
| `private/functions.php`             | Contains authentication, authorization, and security helpers. |
| `private/initialize.php`            | Initializes the application and database connection.          |
| `public/`                           | Contains the public application pages.                        |
| `public/nav.php`                    | Displays shared, personalized navigation.                     |
| `public/admin/`                     | Contains the protected administrator pages.                   |
| `sql/reference_schema.sql`          | Provides the reference database structure.                    |
| `composer.json` and `composer.lock` | Define the required dependencies.                             |
| `.env.example`                      | Provides a template for database configuration.               |

## Roles and Permissions

| Permission     | Visitor | Member | Administrator |
| -------------- | ------- | ------ | ------------- |
| View birds     | Yes     | Yes    | Yes           |
| Create birds   | No      | Yes    | Yes           |
| Update birds   | No      | Yes    | Yes           |
| Delete birds   | No      | Yes    | Yes           |
| Manage members | No      | No     | Yes           |

Visitors see Login and Register in the navigation. Signed-in users see their first name beside Logout. Only administrators see the Manage Members link.

Authentication identifies who is signed in, while authorization determines what that person is allowed to access.

## Administrator Pages

The six administrator pages are located in `public/admin/`.

| Page                | Purpose                                            |
| ------------------- | -------------------------------------------------- |
| `index.php`         | Administrator homepage.                            |
| `members.php`       | Displays the member directory.                     |
| `member.php`        | Displays an individual member's information.       |
| `new_member.php`    | Creates a new member or administrator.             |
| `edit_member.php`   | Updates an existing member's information and role. |
| `delete_member.php` | Confirms and deletes an existing member.           |

All six pages are protected by `require_admin()`.

## Completed Tutorial Steps

- T01: Completed the administrator role-checking function.
- T02: Added personalized navigation and role-based links.
- T03: Completed the `Member::find_all()` method.
- T04: Connected the member detail page to `Member::find_by_id()`.
- T05: Completed administrator member creation.
- T06: Completed administrator member updates.
- T07: Completed administrator member deletion.

The application uses prepared statements for database operations involving user-supplied values. Passwords are hashed, output is escaped, and protected forms use CSRF tokens.

## Local and Webhost Testing

I tested the application locally using MAMP and again after deploying it to Bluehost.

| Test                                                      | Local              | Webhost      |
| --------------------------------------------------------- | ------------------ | ------------ |
| Visitor can view bird records                             | Passed             | Passed       |
| Visitor cannot access bird write pages                    | Passed             | Passed       |
| Visitor cannot access all six admin pages                 | Passed             | Passed       |
| Member can access bird management pages                   | Passed             | Passed       |
| Member cannot access all six admin pages                  | Passed             | Passed       |
| Administrator can access bird and member management pages | Passed             | Passed       |
| Personalized navigation and Logout greeting               | Passed             | Passed       |
| Public registration creates a member account              | Passed             | Passed       |
| Administrator can create member and admin accounts        | Passed             | Passed       |
| Duplicate username and email validation                   | Passed             | Passed       |
| Short password validation                                 | Passed             | Not repeated |
| Member information can be updated                         | Passed             | Passed       |
| Member role promotion and demotion                        | Passed             | Not repeated |
| Existing password is preserved after updating             | Passed             | Passed       |
| Administrator cannot remove their own admin role          | Passed             | Passed       |
| Delete confirmation and cancellation                      | Passed             | Passed       |
| Confirmed deletion removes only the selected account      | Passed             | Passed       |
| Administrator cannot delete their own account             | Passed             | Passed       |
| Invalid and nonexistent member IDs                        | Passed             | Passed       |
| Password hashes are not displayed                         | Passed             | Passed       |
| Unauthorized administrator POST returns 403               | Passed             | Passed       |
| Invalid CSRF token returns 403                            | Passed             | Passed       |
| Private file and directory protection                     | Not tested locally | Passed       |

I verified that unauthorized form submissions did not create additional accounts. I also removed the disposable test accounts and kept a working member and administrator account for testing.

On Bluehost, I confirmed that direct access to `.env`, the SQL reference file, and the private directory was denied.

No unresolved application issues were identified during testing.

## Assignment Questions

### 1. Why do we need require_admin() when the Admin link is already hidden?

Hiding the administrator link only changes what the user sees in the navigation. A visitor or ordinary member could still manually enter an administrator URL. The `require_admin()` function checks the user's role on the server and prevents unauthorized access, including unauthorized form submissions.

### 2. What does from_row() return, and how does the member list use it?

The `from_row()` method takes a database row and returns a `Member` object. The `find_all()` method uses it to convert each database row into a Member object and stores those objects in an array. The member directory then loops through the array to display the member information in an HTML table.

### 3. Why does updating a member preserve their password?

The update method does not include the `password_hash` column in its SQL UPDATE statement. It only updates the member's name, email, username, and role. This allows the administrator to change account information without changing the existing password.

### 4. Why does Delete use a confirmation GET followed by a checked POST?

The GET request displays the member's information and asks the administrator to confirm the deletion. It does not delete anything from the database. The POST request performs the deletion only after checking administrator permissions, the CSRF token, and the selected member. This helps prevent accidental and unauthorized deletions.

## Git and GitHub Workflow

I created the `dev-admin-roles` branch from `main` and completed the assignment on that branch.

After completing T01 and T02, I committed my progress with the message:

`Add admin role check and personalized navigation`

After completing the remaining tutorial steps and testing the application, I committed the changes with the message:

`Complete Assignment 12 member administration tutorial`

I switched back to `main` and successfully merged `dev-admin-roles` using a fast-forward merge. I then pushed both branches to GitHub.

I verified that the assignment files were included while private credentials, generated dependencies, unrelated files, and optional sandboxes were excluded from the assignment commits.

## Webhost Deployment

I uploaded the completed application and Composer dependencies to Bluehost. I created a separate `.env` file using the hosted database settings and verified the required database tables.

I tested visitor, member, and administrator access on the hosted website. I also verified member administration, personalized navigation, validation, authorization, and security protections.

## Project Links

**GitHub:**  
https://github.com/yasminshawamreh/web250-database-driven-websites/tree/main/asgn12

**Hosted Application:**  
https://yshawamreh.com/web250/asgn12/public/index.php

I tested visitor, member, and admin access.
