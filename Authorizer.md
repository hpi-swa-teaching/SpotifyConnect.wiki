**Class: SPOCAuthorizer**

- Stellt eine Authentifizierung mit OAuth2 bereit

# Example Usage
```
auth := SPOCAuthorizer new.
"On first execution you get asked about the client secret and id"
url := auth startAuthorization. 
"Browser öffnet sich automatisch und die url befindet sich in der zwischenablage"

"Now you can use the access token with"
accessToken := auth accessToken.
```

# Success Callbacks
- Falls sich der Nutzer erfolgreich angemeldet und der accesssToken vorliegt werden alle vorher registrierten callbacks getriggert
```
auth registerSuccessCallback: [Transcript showln: 'User is now authorized'].
```