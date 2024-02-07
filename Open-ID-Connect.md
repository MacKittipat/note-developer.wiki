* OpenID Connect or OIDC is an identity protocol.
* Build on top of OAuth 2.0 which provide ID_TOKEN and UserInfo endpoint
  * ID_TOKEN should be small. If App need additional user data, it must call UserInfo endpoint instead
* A standard way to retrieve identity information about a user, such as their name, email address, postal address, and telephone number.
* Add functionality around login and profile info of logged in user
* Enable Single Sign On
* With Authorization code flow, we have to add scope "openid" and Authorization server will return both access_token and id_token

## Reference 
* https://auth0.com/intro-to-iam/what-is-openid-connect-oidc/
* https://www.youtube.com/watch?v=GyCL8AJUhww&ab_channel=GOTOConferences
* https://www.youtube.com/watch?v=t18YB3xDfXI&ab_channel=OktaDev
* https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc