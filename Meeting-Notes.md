# Meeting 13.05

## Schätzen
1. Authentication  $\Rightarrow$ 55
    - via Credentails 
    - Benutzeroberfläche nach Spotify Design (typische Farben, grün/dunkel)
    - kein forgot my passwort
    - user feedback
    - sicher/verschlüssel
    - persistent
2. Device Selection $\Rightarrow$ 13
   - Wechsel des Audiausgabegeräts
   - Wo sollen wir das auswählen? Auswahlmenü als Drop Down
3. Play/Pause Button $\Rightarrow$ 5
4. Skip Button $\Rightarrow$ 5
5. Searchbar $\Rightarrow$ 13
    - Songs suchen
    - auf Anzahl beschränken (Top 5 bis 10 oder default)
    - aus der Suche Song abspielen
6. Volume Slinder $\Rightarrow$ 8

## Anmerkungen
- 2 wöchiger Sprint
- kein Meeting nächste Woche (20.5)
- alle Sachen die wir jetzt geschätzt haben machen
- User Stories zu Such Funktion + Acceptance Criteria
- ReadMe = Wiki übersicht (initiales Einschalten etc., wie was im Hintergrund läuft ins Wiki)
- Disskusions Timer 
- Storyverantwortliche Person schreibt bestenfalls auch Tests

## Feedback
++ Folien brauchen wir nicht immer, aber positiv
++ Klare Motivation
++ Memes
++ Protokol schreiben
++ Github Live umsetzten

### Tips
- Timer
- Zeichen für Zustimmung Abneigung $\rightarrow$ FSR Zeichen
- Schreiben wenn wir Fragen haben!

# 27.05.
## Authorizer
- Login via Creds done
- Success and Error Handling done with http errors
- TODO: UI and Callback if auth process is done

## Pause, Play, Skip, Buttons
- Endpoints Grundlegend implementiert
- Buttons template angefangen
- Slider Morph angefangen
- Problem todo: Empty Response Bodies in some Endpoints if success

## Searchbar
- Funktioniert
- TODO: mouseUp in result list

## Devices
- List Devices Done
- PUT Request not functional

# Meeting 3.6
## Live Demo (aus Endnutzersicht)
- Einloggen war ok
- Suche funktioniert
- Play funktioniert
- Pause funktioniert
- Progress ist ok, Suche + Darstellung ist abgenommen
- Mock-up Design durchgegangen und gutes Layout 
- Song History Funktionalität
- Volume Slider Funktionalität steht
- Device Selection Funktionalität steht

## Schätzen
**für die kommende Woche:** 
- Refactoring 
- UI 
- Bugfixes
- Read Me => Schritt für Schritt Guide

**Schätzen**
- Device Selection: 13
- Read Me schreiben: 3
- Song History: 5
- Result List: 21
- Refactroring Authorizer: 13
- Refactoring Searchbar: 5
- Default Style: 2
- Volume Slider: 13
- Null Object: 13
- Artist Page: später
- Controll Shortcuts: später
- Search with filter: später
- Test Resources in Tests: 5
 
## Prio
1. Play/Pause/concrete
2. Skip
3. Write ReadMe
4. Result List
5. Test Resources
6. Seachrbar Refactoring
7. Authorizer Refactoring

## Feedback
- Knowlege Transfer Sessions => Busfactor großhalten
- switch zu Planning Poker gut
- gut und selbstständiges Arbeiten 

## Learning
- mitschreiben wie viel Zeit was verbraucht (im Board)
- In Progress Spalte sollte leer sein, darin befinden sich gerade die priorisierten User Stories
- Absprachen unter der Wochen nur digital (besser aber noch nicht optimal)

Digitale Demo:
+ Live Feedback besser

# Meeting 10.6

## Sprint Results - MVP Demo
- available Device => grüne Schrift für aktives Gerät; anschaulicher; Devices und Icon für den Button
- Rest funktioniert
- Test Coverage ist erwünscht
- Kunde ist happy
- Volume Slider fixen

## Sprint
- 1 Woche
- Stundenschätzung 24h Budget
- genauer Zeit tracken

## Schätzen
- Refactoring (Alignment, API Endpoints erweitern etc.)
- Layout Integration 2h
- Refactor ApiEndpoint 0,5h
- Refactor ApiEndpoint Player 3h
- Refactor Update PlaybackState 2h
- Volume Slider 0,5h
- Song playing with context 3h
- Searchbar erweitern 3h
- Playlist/Album anzeigen 2h
- Vortrag 8h


## Prios
- Refactoring
- alles andere was geschätzt wurde

## Feedback
- consistency in language
- add user story details (acceptance criteria)
- issues per bug
- moderation in meetings mixed

# Meeting 17.6 

## Sprint Results/Retro
- playlist/album playing => updating bugges sometimes; customer happy
- Devices feature functioning consistantly 
- Volume slider 
- websocket for active polling is not possible
- refactoring done at different parts in the project
- tests

## estimation
- done outside the meeting

## Project presentation slide review
- architecture fine
- hidden slide prepared for awnsering questions
- second slides for zooming in 
- other slides look good (more is better, some may be hidden)
- Tests into TTD an not architecture
- other name for third test category 
- different diagram for "Ausgangsbedingungen" (bad marks at the bottom)
- goog timeline ("zeitlicher Ablauf")
- good gant diagram of developement progress
- development progress: modifiy volume slider bar (different starting point for skip, play/pause etc.; and sprints with different time lengths not shown)
- good open user story slides 
- more numbers, data points (how many closed issues? etc.)
- good practices 
- test slides (higher coverage!; more slides e.g. slides from TDDD, how did our process looked like, how many storypoints did we loose for testing)
- new slides for how did we communicate in the team, how did we solve problems
- how did we meassure pair programming (how did it integrate into our workflow)
- backup slides for some of the other practices; delete some from the slides 

## Retro
- in two weeks
- no meeting next week
- Generalprobe: next week in the meeting slot