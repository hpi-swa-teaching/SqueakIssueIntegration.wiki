# Coding Styles
* sollte etwas nicht genau geregelt sein, schaut euch die Idiome an und diskutiert im Team

## Methodenaufbau
* Methodenname in camelCase
* anwendungsspezifische Namen für temporäre Variablen
* keine Freizeile nach dem Methodennamen
* keine Freizeile nach Deklaration der temporären Variablen
* keine Freizeile nach Initalisierung der temporären Variablen
* auch sonst keine/ wenige Freizeilen
* nutzt Cascaden
```
self
   text: 'foo';
   bar: #baz;
   yourself
```
* keine Freizeile am Ende
* kein Punkt am Ende~~.~~

## Klammerung
* einfache Klammern `(self halt)` ohne Whitespace
* eckige Klammern `[ :each | each destroy ]` immer mit Whitespace
* keine Klammern um unäre Methoden!

## Blöcke
* s. Klammerung (Whitespaces)
* anwendungsspezifische Namen für temporäre Variablen
* kein Punkt am Ende
* Umbruch vermeiden, sonst möglich wie bei Cascaden