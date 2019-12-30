### JWT

# Advantage 

* Stateless. Server don't have to store token. 
* Performance. 
  * No database lookup for checking token validity.
  * JWT can store all information client need in payload such as user info, no round trip to server to get this info.
  * Client can validate token if it has secret key. No round trip to check token validity.