## Run app locally

```bash
meteor --settings development.json
```

## Deploy app in production

### Free

```bash
meteor deploy bioconductor.meteorapp.com --free --mongo --settings production.json
```

The command above often prints the following message:

```
Browserslist: [...] is outdated. Please run:
npx browserslist@latest --update-db
``