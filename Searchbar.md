## How to test the searchbar
Um die **Searchbar** zu testen, muss ein Transcript geöffnet sein und ein globaler [Authorizer](https://github.com/hpi-swa-teaching/SpotifyConnect/wiki/Authorizer) angelegt sein. Folgender Code kann beispielhaft im Workspace ausgeführt werden:
```auth := SPOCAuthorizer new.
url := auth startAuthorization.
accessToken := auth accessToken. 
Smalltalk at: #auth put: auth.
morph := SPOCSearchbar new
```
In der Searchbar kann ein beliebiger Suchtext (Songname, Songtext, Artist, Album, ...) eingegeben werden und die Eingabe wird mit Enter bestätigt. Dann erscheinen im Transcript acht Suchergebnisse in Form von Songs.

## Wie es funktioniert
`SPOCSearchbar `erbt von `RectangleMorph `und ist der rechteckige Hintergrund des Texts. Dazu kommt ein Submorph `SPOCTextInput`, der von `TextMorph `erbt. Dieser Morph reagiert auf Keyboard Events, insbesondere wurde eine `#crAction` hinzugefügt, also das ausgelöste Verhalten, wenn Enter gedrückt wird. Trifft dieses Event ein und ist dieser Morph gerade im Fokus des Cursors, dann wird `searchTracks `auf der `SPOCSearchbar `aufgerufen. Hier wird unter anderem der Input bereinigt (bspw. Leerzeichen gegen "+" ersetzt) und das Dictionary zur Umsetzung des Command Pattern angelegt. Nach dem API Call wird das empfangene JSON-Objekt decoded und in unsere Datenstrukturen `SPOCTrack`, `SPOCArtist `und `SPOCALbum`eingefügt. Solange das scollable Menü noch nicht umgesetzt ist, werden die Suchergebnisse im Transcript angezeigt.