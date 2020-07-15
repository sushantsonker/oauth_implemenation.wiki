Welcome to the oauth_implemenation wiki!
https://tools.ietf.org/html/draft-ietf-oauth-v2-31

Example with dremio

OAuth defines 4 Roles - Resource is the asset in dremio
- Resource Owner - who can grant access to a protected resource - dremio user
- Resource Server - Server hosting the protected resource - apigee
- Authorization Server - The server(OIDC) providing access token to the client after authenticating the resource owner and obtaining authorization 
- Client - Application(Microservice) making the request for the resource on behalf of the resource owner with authorization from the resource owner - apigee

![image](https://user-images.githubusercontent.com/46002392/87550640-493a7180-c67d-11ea-9583-7aa8f22a0f97.png)



