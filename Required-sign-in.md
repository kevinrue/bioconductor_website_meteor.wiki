Some pages should only be accessible to users who have signed in (e.g. `/profile`).

Those pages redirect to the sign-in page.

```js
  // If user is logged in, let them in
  if (user) {
    return (
      <div>
        ...
      </div>
    )
  } else {
    // If user is logging in, give them more time
    if (isLoggingIn) {
      return <Redirect to={location.pathname} />;
    } else {
      // If user is neither logged in nor logging in, redirect them to the signin page
      return <Redirect to='/signin' />;
    }
  }
```

For a concrete example, see [ProfilePage](https://github.com/kevinrue/bioconductor_website_meteor/blob/layout/imports/ui/pages/ProfilePage.jsx#L10).
