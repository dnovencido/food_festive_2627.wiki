# Registration and Login Process

This page documents how users create an account and log in to the Food Festive application.

## Prerequisites

Before testing the authentication process:

1. Start the Docker services by following the project setup instructions in [`Readme.md`](Readme.md).
2. Confirm that the PHP/Apache service and MySQL service are running.
3. Open the application in a browser using the configured application URL. The project routes use the `/employee` base path.

The main authentication pages are:

| Page | URL |
| --- | --- |
| Registration | `/employee/register` |
| Login | `/employee/login` |
| Account page | `/employee/account` |

## 1. Register a new account

1. Open the registration page at `/employee/register`.
2. On the **Sign up to your account** form, enter the following information:
   - **Name** – the user's display name.
   - **Email** – the user's email address.
   - **Password** – the password to use for the account.
   - **Confirm Password** – enter the same password again.
3. Select **Register**.
4. The application validates the submitted form:
   - Name must not be empty.
   - Email must not be empty.
   - Password must not be empty.
   - Password and Confirm Password must match.
   - The email address must not already belong to an existing account.
5. If validation fails, an error message is displayed on the registration page. Correct the information and submit the form again.
6. If the email already exists, the application displays **Email address already exist.** Use a different email address or log in with the existing account.
7. If registration succeeds, the application stores the new user record, creates a session containing the user's ID and name, and redirects the user to `/employee/account`.
8. The account page displays a welcome message using the registered name.

## 2. Log in to an existing account

1. Open the login page at `/employee/login`.
2. Enter the email address associated with the account.
3. Enter the account password.
4. Select **Login**.
5. The application validates that both fields are filled in.
6. The application looks up the account using the submitted email address and checks the password against the stored password value.
7. If the credentials are correct, the application creates a session containing the user's ID and name, then redirects to `/employee/account`.
8. The navigation displays the signed-in user's name. Pages protected by the login check, such as the account and dishes pages, can now be accessed.

## 3. Login validation and error handling

| Situation | Expected result |
| --- | --- |
| Email is empty | **Email is required.** |
| Password is empty | **Password is required.** |
| Email or password does not match an account | **The email that you've entered does not match any account.** |
| User is already logged in and opens the login or registration page | The user is redirected to the account page. |
| User opens a protected page without a session | The user is redirected to the login page. |

## 4. Session behavior

After a successful registration or login, the application starts a PHP session and stores:

- `id` – the authenticated user's database ID.
- `name` – the authenticated user's name.

The session is used to determine whether the user is logged in. When a session exists, the navigation changes from the public menu to the user's account menu.

## 5. End-to-end test checklist

Use this checklist when verifying the feature:

- [ ] Registration page opens successfully.
- [ ] A valid name, email, password, and matching confirmation can be submitted.
- [ ] Empty required fields display the appropriate validation messages.
- [ ] A mismatched password confirmation is rejected.
- [ ] A duplicate email address is rejected.
- [ ] A successful registration redirects to the account page.
- [ ] Login page opens successfully.
- [ ] Valid credentials redirect to the account page.
- [ ] Empty login fields display the appropriate validation messages.
- [ ] Invalid credentials are rejected.
- [ ] A logged-in user can access protected pages.
- [ ] A user without a session is redirected to login when opening a protected page.

## Implementation notes

- Registration is implemented in `src/register.php` and `src/models/registration.php`.
- Login is implemented in `src/login.php` and `src/models/login.php`.
- Session initialization is handled by `src/session.php`.
- Access protection is handled by `src/require_login.php`.
- The authentication flow uses the `users` database table with `id`, `name`, `email`, `password`, and `created_at` fields.

> **Maintenance note:** Before deploying, review the registration model's database-error handling. The current `save_registration()` function exits before returning the newly created user, which can prevent the success redirect from completing. The error output should be handled without terminating the function on a successful insert.

