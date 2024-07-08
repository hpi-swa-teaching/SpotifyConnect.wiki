# SPOCUIComponent
- Abstrakte Klasse für alle UI Components in der App
- Stellt ein Interface für die App und den Authorizer bereit

```smalltalk
app := SPOCApp open.
m := SPOCConcreteUIComponent new.
m app: app.

"Jetzt kann man in der Instanz von m auf die app und den authorizer zugreifen"
m app auth accessToken.
```

# Icon
![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/a577d59e-88c5-4907-95c6-aa5a2118f77c)
```smalltalk
icon := SPOCIcon new.
icon iconAsset:  'assets/play.png'.
```

# BoxedText
- Hat Potential für ein Button, wenn man ihn mit SPOCClickable dekoriert

![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/d5b699cd-5ba8-4cff-9d4b-3220f0bc2477)
```smalltalk
text := SPOCBoxedText new.
text contents: 'Spotify'.
```
# Clickable
- Um einen anderen Morph clickable zu machen kann der Decorater SPOCClickable verwendet werden
```smalltalk
icon := SPOCIcon new.
icon iconAsset:  'assets/play.png'.
clickIcon := SPOCClickable newUsing: icon onClick: [:evnt | icon explore].
clickIcon openInWorld.
```
- Der onClick: kann durch den setter auch noch verändert werden

# Slider
```smalltalk
slider := SPOCSlider new.
slider onValueChanged: [:aValue | Transcript showln: aValue]. "gibt Werte zw. 0 und 100"
"settings, opt."
slider length: 300
slider innerBarColor: Color white;
slider innerBarHoverColor: Color green;
slider outerBarColor: Color gray;
slider nobColor: Color white;

```
- Die Height kann man nicht zur Laufzeit einstellen. Das ist aktuell nur bei Initialisierung über eine Klassenvariable geregelt.
Normaler Zustand

![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/0c627fc9-539a-4ba9-bb4d-37d76af307b6)

Hover Zustand

![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/2991a119-6299-4243-a248-d0604337e9cc)

