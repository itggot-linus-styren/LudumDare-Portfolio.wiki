## 2017-04-28
* Vad du ändrat/lagt till
  * Lagt till idé till wiki.
  * Lagt till målgruppsanalys till wiki.
  * Lagt till stilguide till wiki.
  * Lagt till utvecklingsdagbok till wiki.
* Vad stötte du på för problem/utmaningar?
  * Utmaningen var att komma på en idé, jag valde den här idén för då tycker jag att det är kul.
* Vad är nästa delmål?
  * Jag ska göra klart målgruppsanalys, stilguide och skisser.

## 2017-05-05
* Vad du ändrat/lagt till
  * Skrivt klart målgruppsnalys.
  * Gjort färdig skisser för desktop, tablet och mobil.
* Vad stötte du på för problem/utmaningar?
  * Utmaningen var att komma på vilka mål som målgrupperna hade och företagen hade.
* Vad är nästa delmål?
  * Skriva stilguide.

## 2017-05-08
* Vad du ändrat/lagt till
  * Påbörjat stilguide och skrivt klart rubriker att ha med
  * Reviderat idén och skissen så att ett sökfält lagts till
* Vad stötte du på för problem/utmaningar?
  * Det var svårt att veta vad som behövs vara med i stilguiden för att göra den tillräckligt omfattande för att någon annan ska kunna följa samma stil.
* Vad är nästa delmål?
  * Samma som förra målet; skriva stilguide.

## 2017-05-15
* Vad du ändrat/lagt till
  * Lagt till Roboto typsnitt glyph bild
  * Lagt till primary, secondary, background färgpaletter
* Vad stötte du på för problem/utmaningar?
  * Jag var tvungen att se till så färgerna var optimerade för människor med färgblindhet.
* Vad är nästa delmål?
  * Samma som förra målet; skriva stilguide.

## 2017-05-21
* Vad du ändrat/lagt till
  * Skrivit klart stilguide
* Vad stötte du på för problem/utmaningar?
  * Det var svårt att i förhand komma på den stil som ska appliceras på sidan.
* Vad är nästa delmål?
  * Implementera sid navigation för desktop, iPad samt iPhone.

## 2017-05-22

* Vad du ändrat/lagt till
  * Implmenterat sid navigation för desktop och iPhone.
* Vad stötte du på för problem/utmaningar?
  * Det var jobbigt att hantera alla tre olika sid navigations metoder, men jag kunde återanvända mycket kod jag tidigare utvecklat.
* Vad är nästa delmål?
  * Implementera sid navigation för iPad.

## 2017-05-29

* Vad du ändrat/lagt till
  * Implmenterat sid navigation för samtliga platformar.
  * Ändrat färger på tabbar och drawer.
  * Lagt till ripple effect till tryck.
  * Fixade layouten för spel cards under diverse kategorier.
* Vad stötte du på för problem/utmaningar?
  * Ripple effecten skulle bara verka på några knappar eller listelement och olika färger. Jag använde mig av en do_ripple class och en data-ripple_colour attribut för att lösa desa problem.
* Vad är nästa delmål?
  * Implementera spelartikel sida.


## 2017-06-02

* Vad du ändrat/lagt till
  * Lagt till spelartikel sida för samtliga enheter.
* Vad stötte du på för problem/utmaningar?
  * Det är svårt att få sidan att dynamiskt göra transitioner mellan artiklar och navigationssidan på samtliga platformar med olika layouts. Det blev lite spaghetti javascript kod, men det funkade någorlunda i slutet.
* Vad är nästa delmål?
  * Göra klart sidan; startsidan och tillbaka knapp.

## 2017-06-03

* Vad du ändrat/lagt till
  * Lagt till tillbaka knapp 
  * Fixat startsidan
  * Möjlighet att klicka på spel miniatyrer nu.
  * Eventuella bugfixar
* Vad stötte du på för problem/utmaningar?
  * Tillbaka knappen blev ett special fall eftersom artikeln och navigationssidan delar samma subsida, därför fick jag lägga till en overrideClick boolean som inte tog bort navigationssidan direkt efter du hade klickat på tillbaka knappen.
* Vad är nästa delmål?
  * Nu är jag klar med sidan!