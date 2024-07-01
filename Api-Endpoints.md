Die Klasse `SPOCApiEndpoint` ist eine abstrakte Klasse welche da ist, um einen Api Endpunkt geregelt anzusprechen. 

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
- `executeRequest: request withParams: aParamDictionary`: Hier wird die eigentliche Request mit den Parameterdaten verbastelt und ausgeführt. Siehe Beispiel
  - Hier wird das paramDictionary entsprechend geparsed: In die rawUrl in den Request eingefügt (direkt oder mit '?..=..&..=..') oder als PUT/POST content body.
  - das paramDictionary soll ein Squeak Dictionary sein, was es für keys erwartet kann natürlich frei gewähl werden in der Methode hier, sollte aber natürlich dokumentiert werden.
- `tinkerReponseData: aContentStream`: Hier wird der Response Content Stream in ein entsprechendes Datenformat transformiert, damit die App die Daten entsprechend nutzen kann. 
- `executeTest`: Führt einen Mock Execute aus, die Methode faked den Input für tinkerReponseData. Hierfür kann ein beispielhafter json response als string dort abgelegt werden und auf diesem `readStream` ausgeführt werden. Weiterhin ist es Sinnvoll diese Mock-Daten in Assets auszulagern.
  - Wichtig um Tests für seine konkreten Api Endpoints zu schreiben, gerade um tinkerReponseData zu testen.
- Die konkrete Klassen kann weiterhin spezifische Methonden implementieren, welche dann selbst die `execute: ` nutzt. 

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

tinkerReponseContent: aContentStream
	^ Json readFrom: aContentStream

executeTest
       "Hier kann auch ein entsprechendes Asset verwendet werden"
	^ '{"album":{"album_type":"single","artists":[{"external_urls":{"spotify":"https://open.spotify.com/artist/6sFIWsNpZYqfjUpaCgueju"},"href":"https://api.spotify.com/v1/artists/6sFIWsNpZYqfjUpaCgueju","id":"6sFIWsNpZYqfjUpaCgueju","name":"Carly Rae Jepsen","type":"artist","uri":"spotify:artist:6sFIWsNpZYqfjUpaCgueju"}],"available_markets":[],"external_urls":{"spotify":"https://open.spotify.com/album/0tGPJ0bkWOUmH7MEOR77qc"},"href":"https://api.spotify.com/v1/albums/0tGPJ0bkWOUmH7MEOR77qc","id":"0tGPJ0bkWOUmH7MEOR77qc","images":[{"url":"https://i.scdn.co/image/ab67616d0000b2737359994525d219f64872d3b1","width":640,"height":640},{"url":"https://i.scdn.co/image/ab67616d00001e027359994525d219f64872d3b1","width":300,"height":300},{"url":"https://i.scdn.co/image/ab67616d000048517359994525d219f64872d3b1","width":64,"height":64}],"name":"Cut To The Feeling","release_date":"2017-05-26","release_date_precision":"day","total_tracks":1,"type":"album","uri":"spotify:album:0tGPJ0bkWOUmH7MEOR77qc"},"artists":[{"external_urls":{"spotify":"https://open.spotify.com/artist/6sFIWsNpZYqfjUpaCgueju"},"href":"https://api.spotify.com/v1/artists/6sFIWsNpZYqfjUpaCgueju","id":"6sFIWsNpZYqfjUpaCgueju","name":"Carly Rae Jepsen","type":"artist","uri":"spotify:artist:6sFIWsNpZYqfjUpaCgueju"}],"available_markets":[],"disc_number":1,"duration_ms":207959,"explicit":false,"external_ids":{"isrc":"USUM71703861"},"external_urls":{"spotify":"https://open.spotify.com/track/11dFghVXANMlKmJXsNCbNl"},"href":"https://api.spotify.com/v1/tracks/11dFghVXANMlKmJXsNCbNl","id":"11dFghVXANMlKmJXsNCbNl","is_local":false,"name":"Cut To The Feeling","popularity":0,"preview_url":null,"track_number":1,"type":"track","uri":"spotify:track:11dFghVXANMlKmJXsNCbNl"}' readStream

"Optional kann eine weitere methode hinzugefügt werden"

getTrack: aTrackId
        | dict |
        dict := Dictionary new.
        dict at: #trackId put: aTrackId.
        ^ self execute: dict

```

```
dict := Dictionary new.
dict at: 'trackId' put: '4PTG3Z6ehGkBFwjybzWkR8'.
apiEndpoint := SPOCApiTrack new.
apiEndpoint authorizer: authorizer.
res := apiEndpoint execute: dict.
" bzw "
res .= apiEndpint getTrack: '4PTG3Z6ehGkBFwjybzWkR8'.
Transcript showln: res.
```