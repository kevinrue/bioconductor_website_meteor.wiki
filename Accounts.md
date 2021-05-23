## Set up user accounts

Followed instructions at <https://react-tutorial.meteor.com/simple-todos/07-adding-user-accounts.html>.

```bash
meteor add accounts-password
meteor npm install --save bcrypt
```

However, the form was inserted in the navbar instead of a new page.

## Next steps

- At the moment, only one dummy user account is pre-configured when the app starts up.
  In the future, allow users to create new accounts.

- When routing is set up, move the signup/login form to a separate page again.

- When routing is set up, login/logout will not remain on the same page, unless that page requires login, in which case users will be redirected to the homepage.
