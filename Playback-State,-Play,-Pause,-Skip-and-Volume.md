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
- erwartet: Device ID
- call wird durch PUT realisiert also muss Länge von Data bei der Response mitgesendet werden (`request headerAt: 'Content-Length' put: 0.`)
- wird von SPOCPlayer durch switchPlaybackState aufgerufen, bei einem Klick auf den Button
- bei funktionierender Anfrage wird der Code 204 mitgesendet und eine leere response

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
