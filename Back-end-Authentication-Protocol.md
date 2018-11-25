All back-end below average services will use this protocol for authenticating users against a centralized authentication service or ***AUTH Provider*** (LDAP or a Database of some sort). This protocol defines the rules used by all back-end ***services*** or applications so anyone can create their own custom ***AUTH Provider*** for their own centralized authentication system.

## HTTP Rules and Responses
All HTTP requests will be done using POST. The general premise is if an AUTH token is posted to the ***Auth Provider***, an HTTP 200 Response with the username will be returned meaning that the token is valid. The ***service*** requesting the authentication will now know the authenticating user's username.

Optionally, a username and password may be passed to the ***Auth Provider*** and an AUTH token will be returned to the ***service***. The ***service*** should then relay the AUTH token to the ***client***, and then the ***client*** should then re-authenticate using the token.

[*application/x-www-form-urlencoded*](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST) **IS** required on all POST requests.

### Terminology
*  **AUTH Token:** *An authentication token consisting of 32 randomly generated alpha numeric characters used to represent a successful logon and to identify the* ***client****'s user (username).*

### Data Flow

![term](https://raw.githubusercontent.com/krisdb2009/documentation/master/images/backend.png)

### Responses

``` javascript
POST:
   username=&password=: //Username and Password passed URL encoded (Optional)...
      Logon Success: AUTH Token Returned /*
          The service should pass this information onto the client and request
          the client to re-authenticate using the token. This response should be treated as an
          authentication failure because a token should be required.
      */
      Logon Failure: HTTP 403 Response /*
          An error code or message may be returned on this response.
      */
   token=[&logout]: //Auth token passed. Optionally a logout key.
      Token Valid: : HTTP 200 Response & username returned (If logout key passed, the token will no longer be valid)
      Token Invalid: HTTP 403 Response
```