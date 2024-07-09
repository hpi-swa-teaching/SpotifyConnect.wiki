## Playback State
- Api Endpoint: SPOCApiPlaybackState
- erwartet: Device ID
- wird in SPOC Player aufgerufen in `isPlaying`(Rückgabewert ist ein Bool der angibt ob gerade pausiert ist oder nicht)
- `isPlaying` wird von `switchPlaybackState` aufgerufen und jenachdem welchen bool `isPlaying` zurückgibt wird Musik wieder abgespielt oder pausiert
- bei funktionierender Anfrage wird der Code 204 gesendet und eine leere response

Bsp. Anfrage
```smalltalk
request rawUrl: (request rawUrl, '?device_id=',(aParamDictionary at: #device_id)).
	Transcript showln: request.
	request headerAt: 'Content-Length' put: 0.
	^ self client sendRequest: request
```

## Play
- Api Endpoint: SPOCApiPlay

Für einige Anfragen müssen unterschiedliche Dinge übergeben werden, diese werden im Data Teil der Anfrage mitgesendet und durch die Funktionen wie `build Data with` gebaut. In solchen Fällen muss auch die Größe vom Data Teil mitgesendet werden. Was genau im Parameter Dictionary übergeben wird kann man sehr gut in der Spotify Dokumentation der API nachlesen (Bspw. context_uri, offset,...). Anhand der übergebenen Paramter Dictionary Einträge wird in der Execute Request unterschieden welche Aktion ausgeführt werden soll und welche Größe des Data Teils mitgesendet werden soll.
Folgende Play Funktionen liegen vor:

**play on:**
- erwartet: DeviceID
- Verhalten: spielt den aktuellen Song ab

**playTrack: on:**
- erwartet: erst die TrackID, dann die Device ID
- Verhalten: spielt den aktuellen Song ab auf einem konkreten Gerät
- call wird durch PUT realisiert also muss Länge von Data bei der Response mitgesendet werden (`request headerAt: 'Content-Length' put: 0.`)
- wird von SPOCPlayer durch switchPlaybackState aufgerufen, bei einem Klick auf den Button
- bei funktionierender Anfrage wird der Code 204 mitgesendet und eine leere response

**playTrack: withAlbum: on:**
- erwartet: erst die TrackId, dann die AlbumId und dann die GerätID
- Verhalten: spielt einen speziellen Track aus dem Context eines Albums auf einem speziellen Gerät ab
- hier kümmert sich die Funktionen `buildContextAlbum` um das Bauen des richtigen Strings für die context_uri 

**playTrack: withPlaylist: on:**
- erwartet: erst die TrackID, dann die PlaylistID und dann die GerätID
- Verhalten: spielt einen speziellen Track aus dem Context einer Playlist ab
- hier kümmert sich die Funktionen `buildContextPlaylist` um das Bauen des richtigen Strings für die context_uri 

Bsp. Anfrage
```smalltalk
playTrack: aString withAlbum: anotherString on: aDevice

	self execute: (Dictionary new at: #device_id put: aDevice;
			at: #context_uri put: (self buildContextAlbum: anotherString);
			at: #uris put: (self buildUris: aString);
			yourself)
```

## Pause
- Api Endpoint: SPOCApiPause
- erwartet: Device ID
- call wird durch PUT realisiert also muss Länge von Data bei der Response mitgesendet werden (`request headerAt: 'Content-Length' put: 0.`)
- wird von SPOCPlayer durch switchPlaybackState aufgerufen, bei einem Klick auf den Button
- bei funktionierender Anfrage wird der Code 204 mitgesendet und eine leere response

## Skip
- Api Endpoint: SPOCApiNext
- erwartet: Device ID
- call wird durch POST realisiert also muss Länge von Data bei der Response mitgesendet werden (`request headerAt: 'Content-Length' put: 0.`)
- wird von SPOCPlayer durch skipToNext aufgerufen, bei einem Klick auf den Button
- bei funktionierender Anfrage wird der Code 204 mitgesendet und eine leere response

## Volume
- Api Endpoint: SPOCApiVolume
- erwartet: volume_percent und Device Id
- call durch PUT realisiert also muss Länge von Data bei der Response mitgesendet werden (`request headerAt: 'Content-Length' put: 0.`)
- bei funktionierender Anfrage wird der Code 204 mitgesendet und eine leere response
