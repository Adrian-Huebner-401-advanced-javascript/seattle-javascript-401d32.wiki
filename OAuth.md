# OAuth Class Notes

## Auth as a Service
- OAuth is a standard:
  1. You have to create an "app" on the OAuth providers system
  2. Redirect URI: URI to your own service
  3. Client ID: a handshake credential that identifies your application as one that is authorized to use the auth providers OAuth
  4. Client Secret: Server-side credential that really makes sure that your application is who you say you are
  5. Scopes: What information, does your app need from the auth service

### 4 Roles in this Handshake
1. **Client**: The frontend that attempts to make use of user info
2. **Authorization Server**: This is the OAuth services server
    * urls:
        * One for sending a request for GRANT CODE
        * One for sending requests for Auth Tokens
        * Possibly another for making a request for user info
3. **Resource Server**: This is application server that has protected resources
4. **The User**: This is the owner of both the auth servers info, and the owner of the resource servers info
    * The person who wants access to something

#### How it works

1. Client (a) --------------> Request for GRANT CODE
2. Authorization Server --------------> Resource <--------------- here's your code at your redirect
3. Resource Server (received Code) req Token --------------> includes client secret
4. Authorization Server -----------(res Token)----> Resource Server
5. Request on users behalf (Give us user info)
