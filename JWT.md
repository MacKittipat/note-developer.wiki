### JWT

# Advantage 

* Stateless. Server don't have to store token. No database lookup.
* Performance. 
  * For server to server communication, No round trip communication for validating token because client can create token by itself with secret key which is store in both client and server.
  * No round trip communication, If client has secret key and want to validate the token. Client can validate with secret key.
  * JWT can store all information client need such as user info, no database lookup required.