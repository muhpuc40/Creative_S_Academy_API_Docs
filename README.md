# Creative S Academy API Docs

| File | What it is |
|---|---|
| `creative-s-academy-api.openapi.json` | All API calls with fields and examples (OpenAPI 3.0) |
| `ALL_ROUTES.md` | List of every route |

## Import the JSON

Copy this link:

```
https://raw.githubusercontent.com/muhpuc40/Creative_S_Academy_API_Docs/main/creative-s-academy-api.openapi.json
```

- **Postman:** Import, paste the link, then choose Postman Collection.
- **Insomnia, Bruno, Apidog or Swagger Editor:** import from URL, or download the file and import it.

## Use it

1. Set the base URL to your own API. The default is `http://127.0.0.1:8000/api/v1`.
2. Log in with `POST /student/login`, `/affiliate/login` or `/instructor/login`. A new device also needs the code: `login/send-code`, then `login/verify`.
3. Send the token with every other call: `Authorization: Bearer <token>`

Each user type has its own token.

## Update

After the JSON changes, import the link again and delete the old collection.
