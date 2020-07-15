Welcome to the oauth_implemenation wiki!
https://tools.ietf.org/html/draft-ietf-oauth-v2-31

Example with dremio

OAuth defines 4 Roles
- Resource Owner - who can grant access to a protected resource - dremio user
- Resource Server - Server hosting the protected resource - dremio coordinator
- Authorization Server - The server(OIDC) providing access token to the client(apigee) after authenticating the resource owner and obtaining authorization 
- Client - Application making the request for the resource on behalf of the resource owner with authorization from the resource owner - apigee

