**Class: SPOCAuthorizer**

- Stellt eine Authentifizierung mit OAuth2 bereit

# Example Usage
```
auth := SPOCAuthorizer new.
"On first execution you get asked about the client secret and id"
url := auth startAuthorization. 
"Copy this url to your browser. Make sure to copy it without quotation marks. Then log in with your account. You should be redirected to a blank page showing sucess"

"Now you can use the access token with"
accessToken := auth accessToken.
```

# Success Callbacks
- Falls sich der Nutzer erfolgreich angemeldet und der accesssToken vorliegt werden alle vorher registrierten callbacks getriggert
```
auth registerSuccessCallback: [Transcript showln: 'User is not authorized'].
```