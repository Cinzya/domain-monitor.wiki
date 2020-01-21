# Domain-Monitor
Unser Projekt ist ein Domain Monitor.
Er dient zur Prüfung, ob Wunsch-Domains bereits vergeben bzw. noch verfügbar sind.
Die Überprüfung von mehreren Domains ist möglich.
Die Ergebnisse der Überprüfung werden in einer Tabelle gespeichert. Diese kann nach Domainnamen, Hinzufüge-Datum, Verfügbarkeits-Status und Überprüf-Datum sortiert werden.
Domains, welche man nicht mehr speichern möchte, können aus der Liste gelöscht werden.

Unser Domain-Monitor enthält zudem einen Infotext auf der linken Seite und eine Fußzeile mit Impressum und Datenschutz.
Aus Zeitgründen sind diese Punkte nicht verfügbar, sie dienen lediglich als Dummy.

## Herangehensweise
Im Rahmen unseres Moduls Web Engineering wurden verschiedene JavaScript Frameworks besprochen. Dadurch lernten wir React Redux kennen. Da wir uns mit diesem Framework für das Referat näher auseinandersetzen mussten, fanden wir auch Gefallen an der Struktur.
Wir hatten im Allgemeinen noch keine Kenntnisse in JavaScript und begannen das Projekt damit, uns über JS zu informieren. Durch die fehlende Programmiererfahrung unsererseits kamen wir dabei nur sehr schleppend voran.
Da React eine gewisse Ordnung mitbringt, entschieden wir uns unser Projekt auch in React umzusetzen.

Das geschah mit Aufteilung der Logik in verschiedene Components. Dadurch erhält man eine übersichtliche Struktur. Für Anfänger ist das hilfreich.
Unsere Components bestehen aus:
* **intro.js** // Enthält den Introtext auf der linken Seite der Website
* **input-field.js** // Enthält das Eingabefeld, in dem die Wunschdomain eingetragen werden kann und den Hinzufügen-Button, welcher die Aktion der Domain-Prüfung auslöst
* **list.js** // Enthält die Liste, in der die Domains gespeichert und angezeigt werden
* **navigation.js** // Enthält die Fußzeile mit Impressum und Datenschutz
* **row.js** // Enthält die Tabelle, in der die einzelnen Zeilen gespeichert werden

## Erste Schritte
Anfangs erarbeiteten wir User Stories für unser Projekt. Daraus wurde deutlich, welche Vorstellungen wir hatten und konnten diese stückchenweise abarbeiten. Wir dachten zunächst auch an eine BackEnd-Lösung.
Die jeweils abgefragten Domains sollten in der Liste angezeigt werden, wenn sich User einloggen.
Zudem dachten wir an eine Intervall-Überprüfung, bei der der User selbst in den Einstellungen auswählen konnte, in welchem zeitlichen Abstand die Verfügbarkeit der Domains überprüft werden soll.
Der User sollte daraufhin eine Mail mit den Informationen bekommen.
Ebenfalls dachten wir an eine Speicherung der Domains in der Liste, sobald diese geschlossen wird (Serviceworker) und an einen Refresh-Button, bei dem per Klick alle hinzugefügten Domains erneut abgefragt und überprüft werden.

Wir sammelten grundlegende Informationen über React Redux und begannen mit React Tutorials auch im Rahmen der Präsentation zu arbeiten und uns in die Materie einzulesen.
Wir erarbeiteten ein Konzept der Website, welche Funktionen verwendet werden sollen und brachten das grobe Design zunächst zu Papier.
Wir lernten GitHub kennen und informierten uns über das Arbeiten mit der Plattform.
Die Umsetzung des Konzepts zu einer HTML-Struktur und das dazugehörige Design in CSS fiel uns als Anfang sehr leicht.
Nach der Installation von React wurde die HTML-Seite in die oben genannten Components aufgeteilt.

## Arbeiten am Projekt
Als Voraussetzung der Projektarbeit diente das Scrum-Verfahren, in dem wir uns kleine Ziele für jeweils 2 Wochen setzten, an denen auch mit dem Dozenten innerhalb der Review der Projektstand besprochen wurde.

Da ein Großteil der Gruppe noch nicht wirklich praktische Erfahrungen mit Programmierung sammeln konnte, fiel es uns sehr schwer in das Projekt hineinzufinden. Deshalb konnten wir einen Daily-Scrum nicht umsetzen. Auch im Hinblick auf andere Module innerhalb unseres Studiums wäre ein Daily Scrum nicht umsetzbar gewesen.
Durch das Scrum-Verfahren und der damit verbundenen Review fiel uns sehr schnell auf, dass unsere Ziele für das Projekt doch sehr hoch ambitioniert waren. Wir beschlossen deshalb gemeinschaftlich auf die BackEnd-Lösung zu verzichten und uns nur dem FrontEnd zu widmen. Dadurch fiel ebenfalls die Intervall-Überprüfung und die Mail-Benachrichtigung weg.

Da wir uns auch im Umgang mit Git noch unsicher waren und um zu vermeiden, dass die Person mit den meisten Kenntnissen den Großteil des Code schreibt, eröffneten wir verschiedene Branches zu jeweiligen Aufgaben. Das führte dazu, dass der Großteil der Gruppe kaum Commits auf dem Master Branch hat.
Damit uns der Einstieg in das Projekt leichter fiel, versuchten wir gemeinsam zu programmieren und gemeinsam den Code zu verstehen.
Wir erarbeiteten auch gemeinsam Tutorials, insbesondere das React Tutorial mit dem Tic Tac Toe Spiel, um besseres Verständnis erlangen zu können. Diese Tutorials haben auf jeden Fall geholfen, jedoch müsste man "als Anfänger" einfach mehr üben, um ein Gespür zu bekommen.

Für die API Abfrage bezüglich der Prüfung von Domains wurde https://domain-availability-api.whoisxmlapi.com/ verwendet.
Dort registrierten wir uns und erwarben so den API Key, welcher durch den kostenlosen Account jedoch ein Limit von 500 Aufrufen im Monat hat. Bei der Entwicklung des Domain-Monitors kam das teilweise sehr schnell zusammen.

**Redux:**
Ursprünglich hatten wir vor, React zusammen mit Redux zu verwenden.
Die Installation von Redux als Verwaltungstool hat auf dem Branch _reduxtest_ leider nach längeren Versuchen nicht funktioniert. Das Problem hierbei war die Verknüpfung zwischen Redux und React. Das lag vermutlich daran, dass React Redux durch das Referat in erster Linie theoretisch verstanden wurde. Aufgrund des großen Zeitverlusts haben wir auch diese Idee verworfen und unser Projekt nur mit React entwickelt. 
In der Phase des Testings hat sich unser Project Lead nochmals mit Redux beschäftigt. Das Setup hat auf dem Branch _redux_ funktioniert. Da sich der Großteil der Gruppe aber bereits im React Testing befand, blieb keine Zeit mehr sich ausführlich mit Redux bzw. Testing in Redux zu befassen. Gemeinschaftlich wurde demnach beschlossen, Redux nicht zu verwenden.

**Refresh-Button:**
Die Idee und das Konzept hinter dem Refresh-Button war, dass mit diesem die in der Liste gespeicherten Domains hinsichtlich ihrer Verfügbarkeit und dem Datum ihrer letzten Überprüfung aktualisiert werden sollten.
Der Button wurde auf dem Branch "refreshbutton" angefangen und wenn man sich den Domain Monitor dort anschaut, findet man auch den "Aktualisieren"-Button. Er wurde in input-field.js angelegt und mit einer Funktion in list.js vernüpft. Das Problem bei der Umsetzung war, dass das Zugreifen auf die States der Domains, die in der Liste gespeichert wurden, sich als schwierig gestaltete. Das lag daran, dass beim Zugriff auf `this.state.domains.domainName` undefined als Ergebnis geliefert wurde. Aufgrund fehlendem Verständnis und vor allem fehlender Zeit wurde der Refresh-Button dann auf Eis gelegt, um sich auf die weiteren Probleme des Projekts fixieren zu können.

**Service Worker:** <br>
Da wir uns gegen ein Backend entschieden hatten, aber trotzdem nicht wollten, dass die Informationen über Domains bei jedem Reload der Seite verloren gehen, entschieden wir uns einen Service Worker zu implementieren. Dieser sollte die Daten dann im Browser Cache speichern, sodass sie bei einem erneuten Aufruf der Seite, sowie bei fehlender Internetverbindung, noch verfügbar sind. Dies erprobten wir an einer einfachen Beispielseite. <br>
Die Implementierung eines Service Workers (SW) läuft in etwa so ab:<br><br>
Zuerst muss der SW registriert werden und ihm wird ein Scope zugewiesen, in dem er laufen soll.  

```javascript
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/sw_prototype/sw.js', { scope: '/sw_prototype/' }).then(function(reg) {
      // Registrierung erfolgreich
      console.log('Registrierung erfolgreich. Scope ist ' + reg.scope);
    }).catch(function(error) {
      // Registrierung fehlgeschlagen
      console.log('Registrierung fehlgeschlagen mit ' + error);
    });
  };
```

Dann folgt die Aktivierung, in dem der Offline Cache mit den gewünschten Daten gefüllt wird. 

```javascript
self.addEventListener('install', function(event) {
    event.waitUntil(
      caches.open('v1').then(function(cache) {
        return cache.addAll([
          '/sw_prototype/',
          '/sw_prototype/index.html',
          '/sw_prototype/css/style.css',
          '/sw_prototype/app.js',
          '/sw_prototype/image-list.js',
          '/sw_prototype/img/cat1.jpg',
          '/sw_prototype/img/cat2.jpg',
          '/sw_prototype/img/cat3.jpg',
          '/sw_prototype/img/cat4.jpg',
          '/sw_prototype/img/cat5.jpg'
        ]);
      })
    );
  });
```
Mit Hilfe eines fetch-Events kann man nun dem SW sagen, was er mit den gecachten Daten anfangen soll. Hier begannen aber die Probleme. In der Console bekamen wir die Bestätigung, dass der SW erfolgreich registriert wurde und unter Sources stand SW (activated). Allerdings schafften wir es nicht, dass die Daten offline wiedergegeben wurden, also die eigentliche Funktion des SW. Das war unser Stand beim nächsten Sprint Review. Dort entschieden wir zusammen mit dem Dozenten, den Service Worker aus Zeitgründen zu verwerfen. 


## Testing
Da wir Probleme hatten, unseren eigenen Code richtig zu verstehen, schrieben wir zu einzelnen Funktionen Dokumentationen, welche uns auch als Grundlage für die Testings dienen sollte. Das half uns, den Code besser zu verstehen.
Nach wochenlanger Recherche bezüglich dem Testing in React und der nicht funktionierenden Umsetzung, baten wir den Dozenten um Hilfe.
Insgesamt war das Testing der langwierigste Prozess des ganzen Projekts. Zeitlich haben wir uns damit ca. 6 Wochen beschäftigt.

### Besonderheiten in React
React testet mit Jest, ein JavaScript-Test-Framework.
Mit der Installation von React wird Jest automatisch mit eingebunden. Es ist auch der Test-Runner in React Apps, die mit create-react-app erstellt wurden. Zusätzlich haben wir Enzyme installiert, eine ausgereifte React-Testbibliothek von AirBnB, die sowohl in node als auch im Browser funktioniert. Enzyme bringt viele Features mit, mit denen sich React Components einfacher testen lassen.

### Herangehensweise und Probleme

Zuerst haben wir uns mit der Materie der Testings auseinandergesetzt. Wir haben uns in Dokumentationen von Jest eingelesen und viele Praxisbeispiele und Tutorials angesehen. Dbei haben wir festgestellt, dass die Vorgehensweise in jedem Tutorial bzw. Praxisbeispiel oder Dokumentation anders ist. Beispielsweise benutzten viele unterschiedliche Tools, wie die Testing Library in React, Enzyme von AirBnB, die React Test Utils, oder auch jeweils nur eines dieser. Dadurch lernte man keine klare Struktur kennen.

Wir begannen unsere Tests damit, die einzelnen Components und deren rendering zu testen, da bei React allgemein der Fokus auf dem Rendering liegt. Wir testeten auch, ob Buttons oder Texte richtig gerendert werden.
Danach fingen wir gezielt an die Klickfunktionen der Buttons zu testen und ob die dabei ausgelösten Funktionen auch wirklich aufgerufen werden.

Durch die Code Coverage lassen sich unsere Tests überprüfen. 
Unsere Compare(key) Funktion, welche für die Sortierung der Liste verantwortlich ist, liegt für das Testing nicht innerhalb des List Components, sondern in einer separaten Datei (comparefortesting.js). Die Compare(key) Funktion wurde in plain JavaScript umgeschrieben und ohne React getestet. Leider wird der Test nicht in der Coverage berücksichtig.

Da es sich bei den React Components um wiederverwendbare Einheiten handelt, eignen sich Unit Tests am besten.
Der Mehrwert des React Testings liegt überwiegend bei dem Rendering. Bei den einzelnen Components wird getestet, ob sie richtig gerendert werden.

**Probleme Zusammengefasst:**
- großer Zeitaufwand wurde benötigt
- Fehlendes Programmierverständnis
- zu hohe Anforderungen von uns selbst am Anfang
- Fühlen von Hoffnungslosigkeit führte zu Demotivation
- generell saßen wir oft stundenlang online zusammen und haben versucht Probleme im Code zu lösen ohne richtige Ergebnisse
- größtes Problem: Testing

**Verworfene Ideen:**
- BackEnd-Lösung
- Intervallüberprüfung
- Mail-Benachrichtigung
- Redux
- Refresh-Button
- Serviceworker

**Ausbaufähigkeit des Projekts**
- Fehlermeldung anpassen (Falsche Eingabe beispielsweise bei Verwendung von Ä, Ü, Ö/ oder wenn keine API-Calls mehr möglich sind, da das Limit der Aufrufe erreicht wurde)
- Festes Vergeben von IDs, um Chancen der Doppelung auszuschließen
- Implementieren des Service-Workers, um eine Speicherung der Domains in der Liste zu ermöglichen
- Die Compare(key) function ist zwei mal in unserer App vertreten (in list.js und in comparefortesting)
Lösung hierfür: Diese Funktion aus der seperaten Datei zurück in list.js importieren, wenn die einzelne Datei verwendet werden soll
- list.js könnte nochmals in kleinere Components unterteilt werden. Unklar dabei ist für uns jedoch, ob es das Problem mit den vielen Funktionen innerhalb eines Components lösen wird


## Feedback
Eine längere Einarbeitungszeit für Anfänger wäre ganz gut gewesen. 
So hatte man ständig neue Deadlines und Abgaben und konnte sich nicht richtig auf Verständnis fokussieren.
Durch die fehlenden Skills oder dem allgemeinen fehlenden Programmierverständnis wurden die Erwartungen an den Kurs etwas zu hoch eingeschätzt.
Wir gaben uns Mühe, zu verstehen, zu schreiben, zu testen, aber am Ende nur mit bedingtem Erfolg.