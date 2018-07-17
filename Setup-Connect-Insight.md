
- Register at Auth0 (get invited)
- Configure postgres
```
psql -U postgres
create user <me> with SUPERUSER CREATEDB;
```
  - Create .pgpass file
```
-:-:-:<network user>:<password>
```

- Setup .env
```
cp .env.sample to .env
```
  - From auth0 add the client id and secret for careport-staging to the .env.
```
AUTH0_CLIENT_ID=<some value>
AUTH0_CLIENT_SECRET=<some value>
GUIDE_API_PASSWORD=Password
GUIDE_HTTP_BASIC_PASSWORD=Password
GUIDE_URL=http://localhost:3000
```

- Ask someone to create user on careport-staging and production.

- Rest of setup
```
bin/setup
```

- In `rails c`
```
User.create(email: "aruna.vedula@careporthealth.com", uid: "auth0|5b27e7dac4e1ce04c2705971")
```
