## How it works:
Bei klicken des Buttons beschriftet mit `"available Devices"` wird eine `GET` Request gemacht, um alle verfügbaren Devices über den Endpoint `SPOCAPIDevices` zu bekommen. Diese werden dann in `buildResultMorphFrom:` zu Buttons eines Scrollable Panels formatiert (hierbei wurde sich an die Implementation von Searchbar gehalten). Bei Klick auf einen dieser Buttons, wird dann eine `PUT` Request gemacht über den Endpoint `SPOCAPISwitchDevice` und es wird erneut eine Request über `SPOCAPIDevices` getan, um die Anzeige aktuell zu halten

## How you test it:
```
app := SPOCApp new.
app auth startAuthorization.

comp := SPOCSwitchDevice new app: app; yourself.
comp openInWorld.
```

Zum testen den Code oben ausführen.