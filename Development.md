## Source code

Zdrojový kód je udržován v prostředít GIT na serveru GITHub https://github.com/czechinvest/webmap

## Build system

Aplikace bude psana v EcmaScriptu 6 s vyuzitim transpileru Babel. Pro build bude pouzit balickovac Webpack. Syntaxe bude kontrolovana pomoci ESlintu (common schema).

* npm5
* WebPack
* Babel
* ESlint

## Libraries

Aplikace bude postavena na frameworku React/Redux. Mapova cast bude resena knihovnou OpenLayers.

* React
* Redux
* OpenLayers

Aplikace bude postavena modulove. Výchozí stav bude moci byt prepsan konfiguraci ve formatu objektu. Do globalniho objektu window bude exportovan objekt napr. cimap, ktery bude slouzit jako jakesi jednoduche API k mapove aplikaci. Toto API bude zpocatku obsahovat pouze metodu napr. `createMap(conf, "map")`, ktera podle id selectoru vykresli mapu do zvoleneho elementu.   Aplikace bude responzivni, budeme pripraveni (implementujeme) moznost zapnuti na fullscreen a v nespecifikovane velikosti divu.

Aplikace nebude testovana unit testy.

Integrační testy zvážíme.

## Lokalizace 

Lokalizační soubory jsou rozděleny do 4 částí, které lze naleznout v ```src/components/lang/messages/```:
* aplikační část
* * ```app.js``` (tlačítka)
* datová část
* *```attributtes.js```
* * ```categories.js```
* * ```layers.js```