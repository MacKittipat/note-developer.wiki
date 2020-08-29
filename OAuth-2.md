# OAuth 2

* Authorization Framework / Open standard for Authorization.

## Actors
* Resource Owner
* Client (Application)
* Resource Server 
* Authorization Server

## Token Type
* Access Token 
  * Uses to access the Resource Server.
  * Meant to be short-lived
* Refresh Token 
  * Use for get a new access token

## Token Format 
* JWT, https://github.com/MacKittipat/note-developer/wiki/JWT

## OAuth Flow 

* Authorization Code Flow
  * Example, Web or App that is using Google or Facebook account for login.
* Client Credential Flow
  * Example, Server to Server.
  * Client is also the Resource Owner. No end-user authorization is needed.
  * Client holds the Client ID and Client Secret and uses them to get an Access Token from the Authorization Server.
* Implicit Flow (Legacy)
  * Example, Single Page Application.
  * Cannot store Client Secret.
* Resource Owner Password Flow (Legacy)
  * Example, Trusted clients, Desktop application.
  * Resource Owner enter credential into Client and it will be sent to Authorization server to get the token.


## Reference
* https://developer.okta.com/blog/2017/06/21/what-the-heck-is-oauth
* https://auth0.com/docs/authorization/which-oauth-2-0-flow-should-i-use
* https://alexbilbie.com/guide-to-oauth-2-grants/

## Sample implementation 
* https://github.com/MacKittipat/mac-boot-oauth2