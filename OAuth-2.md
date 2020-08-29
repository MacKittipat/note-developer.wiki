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
  * Example, Login to application using Google or Facebook account.
* Client Credential Flow
  * 
* Implicit Flow (Legacy)
  * Use for Single Page Application
* Resource Owner Password Flow (Legacy)
 * 

## Reference
* https://developer.okta.com/blog/2017/06/21/what-the-heck-is-oauth
* https://alexbilbie.com/guide-to-oauth-2-grants/

## Sample implementation 
* https://github.com/MacKittipat/mac-boot-oauth2