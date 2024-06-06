# Unterscheidung `result` & `item`
* Ein `result` ist eine Instanz einer Unterklasse von `SPOCDataModel` ohne graphische Repräsentation.
* Ein `item` ist ein Morph als graphische Repräsentation eines `result`. Es enthält einen `background`, `primaryText` als `SPOCBoldText`, `secondaryText` und ggf. einen `tertiaryText` als `SPOCPlainText`.
* `results` und `items` sind OrderedCollections.

# ResultList
* Eine `SPOCUIComponent`, die aus einem `SPOCBoldText` und einem `SPOCScrollablePanel` besteht.
* Mit `updateResults:`