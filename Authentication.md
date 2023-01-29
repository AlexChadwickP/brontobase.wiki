BrontoBase comes with a very simple authentication solution. It comes with a minimal `users` table out of the box that cannot be modified. The reason why is because of our philosophy of keeping things easy and simple.

Instead if you need to store more user data, you can create a new table as described in the **Database** page.

# Signing up
BrontoBase provides an API endpoint for signing users up:
`POST /api/auth/signup`
The body should be a JSON object with the following schema:
```ts
{
  "email_address": string,
  "password": string
}
```
The `users` table has a `UNIQUE` constraint on the `email_address` column, so there cannot be 2 users with the same email address.

The controller will attempt to set a cookie with an JWT token called `brontobase_jwt`

# Signing in
Similarly, there's an API endpoint for signing users in:
`POST /api/auth/signin`
The body should be the same as the `signup` one:
```ts
{
  "email_address": string,
  "password": string
}
```

The controller will attempt to set a cookie with an JWT token called `brontobase_jwt`