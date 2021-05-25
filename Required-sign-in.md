Some pages should only be accessible to users who have signed in (e.g. `/profile`).

Those pages redirect to the sign-in page.

```
  if (!user) {
  	return <Redirect to='/signin'/>;
  }
```

For a concrete example, see [ProfilePage](https://github.com/kevinrue/bioconductor_website_meteor/blob/layout/imports/ui/pages/ProfilePage.jsx#L10).
