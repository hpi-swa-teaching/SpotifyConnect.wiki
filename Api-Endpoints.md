Die Klasse `SPOCApiEndpoint` ist eine abstrakte Klasse, um einen Api Endpunkt geregelt anzusprechen. 

- Um diese abstrakte Klassen für einen konkreten Endpunkt zu verwenden muss eine Subklasse erstellt werden und dann einige Methoden überschrieben werden
- Man könnte sagen, dass es sich um ein Command Pattern handelt

# Requests
Ein ApiEndpunkt kann mit gesetztem Authorizer mittels `execute: aParamDictionary` verwendet werden.
- Falls der Response-Code 200 dann wird das Ergebnis von `tinkerResponseData` zurückgegeben.
- Falls der Response-Code 401 ist wird einmalig versucht den Access Token zu refreshen und die Requests wird erneut gestellt
- Falls ein anderer Response Code kommt oder ein anderer Fehler aufgetreten ist wird eine Instanz der Klasse `SPOCApiEndpointResult` zurückgegeben mit Informationen über die Response oder ein entsprechener Error

# Subclass Responsibilities

- `endpoint`: Für die Identifizierung des Endpoints, also der Link. Bei dem Endpunkt [https://api.spotify.com/v1/tracks/{id}](https://developer.spotify.com/documentation/web-api/reference/get-track) soll 'v1/tracks/' zurückgegeben werden
- `endpointMethod`: Für die HTTP Method, also 'GET', 'PUT, 'POST', ...
- `executeRequest: request withParams: aParamDictionary`: Hier wird die eigentliche Request mit den Parameterdaten ausgeführt. Siehe Beispiel.
  - Es wird das paramDictionary entsprechend geparsed: In die rawUrl in den Request eingefügt (direkt oder mit '?..=..&..=..') oder als PUT/POST content body.
  - das paramDictionary soll ein Squeak Dictionary sein, was es für keys erwartet kann frei gewählt werden in der Methode hier. Das sollte dokumentiert werden.
- `tinkerReponseData: aContentStream`: Hier wird der Response Content Stream in ein Datenformat transformiert, in welchem die App die Daten nutzen kann. 
- `executeTest`: Führt einen Mock Execute aus, die Methode lädt den Input für tinkerReponseData aus einem Asset was entsprechend angelegt werden muss. Hierfür kann ein beispielhafter json response als Plaintext in eine Datei geschrieben werden.
  - Wichtig um Tests für seine konkreten Api Endpoints zu schreiben, gerade um tinkerReponseData zu testen.
- Die konkrete Klasse kann weiterhin spezifische Methoden implementieren, welche dann selbst die `execute: ` nutzt. 

# Example Usage
- Example für den Endpunkt [https://api.spotify.com/v1/tracks/{id}](https://developer.spotify.com/documentation/web-api/reference/get-track)

Klasse SPOCApiTrack
```smalltalk
endpoint
        ^ 'v1/tracks/'

endpointMethod
	^ 'GET'

executeRequest: request withParams: aParamDictionary
	request rawUrl: (request rawUrl, (aParameterDictionary at: 'trackId')).
	
	^ self client sendRequest: request

tinkerReponseContent: aContentStream
	^ Json readFrom: aContentStream

executeTest
       ^ self loadMockdataFromAsset: 'trackResponse'

"Optional kann eine weitere methode hinzugefügt werden"

getTrack: aTrackId
        | dict |
        dict := Dictionary new.
        dict at: #trackId put: aTrackId.
        ^ self execute: dict

```

```smalltalk
dict := Dictionary new.
dict at: 'trackId' put: '4PTG3Z6ehGkBFwjybzWkR8'.
apiEndpoint := SPOCApiTrack new.
apiEndpoint authorizer: authorizer.
res := apiEndpoint execute: dict.
" bzw "
res := apiEndpint getTrack: '4PTG3Z6ehGkBFwjybzWkR8'.
Transcript showln: res.
```