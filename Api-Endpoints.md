Die Klasse `SPOCApiEndpoint` ist eine abstrakte Klasse welche um einen Api Endpunkt geregelt anzusprechen. Um diese abstrakte Klassen für einen konkreten Endpunkt zu verwenden muss eine Subklasse erstellt werden und dann einige methoden geändert werden.

- Man könnte sagen, dass es sich um ein Command Pattern handelt

# Subclass Responsibilities

- `endpoint`: Für die Identifizierung des Endpoints, also der Link. Bei dem Endpunkt [https://api.spotify.com/v1/tracks/{id}](https://developer.spotify.com/documentation/web-api/reference/get-track) soll 'v1/tracks/' zurückgegeben werden
- `endpointMethod`: Für die HTTP Method, also 'GET', 'PUT, 'POST', ...
- `executeRequest: request withParams: aParamDictionary`: Hier wird die eigentliche Request mit den Parameterdaten verbastelt und ausgeführt. Siehe Beispiel
  - Hier wird das paramDictionary entsprechend geparsed: In die rawUrl in den Request eingefügt (direkt oder mit '?..=..&..=..') oder als PUT/POST content body.
- `tinkerReponseData: aReponse`: Hier wird der Response in ein entsprechendes Datenformat transformiert, damit die App die Daten entsprechend nutzen kann. Ebenfalls ist hier Fehlerbehebung wichtig.



# Example Usage
- Example für den Endpunkt [https://api.spotify.com/v1/tracks/{id}](https://developer.spotify.com/documentation/web-api/reference/get-track)

Klasse SPOCApiTrack
```
endpoint
        ^ 'v1/tracks/'

endpointMethod
	^ 'GET'

executeRequest: request withParams: aParamDictionary
	request rawUrl: (request rawUrl, (aParameterDictionary at: 'trackId')).
	
	^ self client sendRequest: request

tinkerReponseData: aReponse
	^ Json readFrom: aReponse content readStream	

```

```
dict := Dictionary new.
dict at: 'trackId' put: '4PTG3Z6ehGkBFwjybzWkR8'.
apiEndpoint := SPOCApiTrack new.
apiEndpoint authenticator: authenticator.
res := apiEndpoint execute: dict.
Transcript showln: res.
```