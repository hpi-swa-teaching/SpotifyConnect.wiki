**Class: SPOCAuthenticator**

- Stellt eine Authentifizierung mit OAuth2 bereit

# Example Usage
```
authenticator := SPOCAuthenticator new.
url := authenticator startAuthentication. 
"Copy this url to your browser and log in with your account. You should be redirected to a blank page showing sucess"

"Now you can use the access token with"
accessToken := authenticator accessToken.
```