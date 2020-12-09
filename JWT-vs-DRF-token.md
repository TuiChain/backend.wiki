# Main differences between DRF e JWT tokens

## DRF token
* One token for all sessions
* No timestamp on the token

## JWT token
* One token per session
* Expiry timestamp on each token

# How they authenticate the user

## DRF token
1. Database access to fetch the user associated with the token
2. Verify user's status
3. Authenticate the user

## JWT token
1. Decode token (get payload)
2. Verify token timestamp (expiry)
3. Database access to fetch the user associated with the id in the payload
4. Verify user's status
5. Authenticate the user


# Pros
## DRF token
* Allows forced-logout by replacing the token in the database (ex: password change)
## JWT token
* Token with an expiration time
* No database hit unless the token is valid


# Cons
## DRF token
* Database hit on all requests
* Single token for all sessions
## JWT token
* Unable to recall the token without tracking it in the database
* Once the token is issued, anyone with the token can make requests
* Specs are open to interpretations, no consensus on how to do refresh

Through some research about these to ways of authentication, next are going to be present som conclusion about the differences between them 

* DRF token seems to be slower than the JWT since, in user requests, there is always going to be a hit in the database.

* Through JWT it's not possible to know previous tokens used unless they are saved in a database. 

* (JWT) if a user 1 has a token that user 2 is using, that user 1 can make requests and impersonate the user 2. However, unlike DRF, JWT tokens are ruled by sessions, which means, after a certain time, the tokens stops being active and it's necessary to renew that token improving the method of authentication 

* The DRF token is easier and more logical to program and leaves less space to interpretations and programing flaws or errors.