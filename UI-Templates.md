Generic UI Templates to build the interactive UI fast

# Icon
![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/a577d59e-88c5-4907-95c6-aa5a2118f77c)
```
icon := SPOCIcon new.
icon iconAsset:  'assets/play.png'.
```

# BoxedText
- Hat Potential für ein Button, wenn man ihn mit SPOCClickable dekoriert

![image](https://github.com/hpi-swa-teaching/SpotifyConnect/assets/24360071/d5b699cd-5ba8-4cff-9d4b-3220f0bc2477)
```
text := SPOCBoxedText new.
text contents: 'Spotify'.
```
# Clickable
- Um einen anderen Morph clickable zu machen kann der Decorater SPOCClickable verwendet werden
```
icon := SPOCIcon new.
icon iconAsset:  'assets/play.png'.
clickIcon := SPOCClickable newUsing: icon onClick: [:evnt | icon explore].
clickIcon openInWorld.
```
- Der onClick: kann durch den setter auch noch verändert werden