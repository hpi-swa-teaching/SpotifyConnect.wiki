## How it works:
Bei klicken des Buttons beschriftet mit `"available Devices"` wird eine `GET` Request gemacht, um alle verfügbaren Devices über den Endpoint `SPOCAPIDevices` zu bekommen. Diese werden dann in `buildResultMorphFrom:` zu Clickables eines Scrollable Panels formatiert. Bei Klick auf einen dieser Clickables, wird dann die Methode `SwitchDeviceClicked:` mit einer übergebenen DeviceID (die bei erstellen des Buttons hinterlegt wurde) eine `PUT` Request gemacht. Diese Request findet über den Endpoint `SPOCAPISwitchDevice` statt und es wird erneut eine Request über `SPOCAPIDevices` getan. Bei erfolgreichem Durchführen der Anfrage schließt sich das Scrollable Panel und das Device wird gewechselt.

## How you test it:
```
app := SPOCApp new.
app auth startAuthorization.

comp := SPOCSwitchDevice new app: app; yourself.
comp openInWorld.
```

Zum testen den Code oben ausführen. Dann den Button Available Devices klicken und eines der aufgeführten Geräte per Klick ausführen.
