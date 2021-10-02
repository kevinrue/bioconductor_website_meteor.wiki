## Setup

At the root of the project, create a file called `development.json` that includes the following information.

```
{
  "github": {
    "clientId": "STRING",
    "secret": "STRING",
    "redirect_uri": "http://localhost:3000/_oauth/github"
  }
}
```

TODO: link to a resource that explains how to replace `STRING`.

## Actions

- Change directory to the root of the project
- Run the command `meteor --settings development.json`
