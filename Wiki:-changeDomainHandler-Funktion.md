Die `changeDomainHandler` Funktion ist allgemein dafür zuständig, den Wert des Eingabefelds in einem _property_ des Konstruktors zu speichern. 
Die Funktion nimmt ein Argument `(event)`, das gleich mit unserer gewünschten Information ersetzt wird.<br><br>
Der Aufruf `this.setState()` sorgt dafür, dass diese Änderung in den State übertragen wird. `domainName` ist der Name des _propertys_, in dem wir die Informationen des Eingabefelds speichern möchten. Schließlich wird der Wert des Eingabefeldes mit `event.target.value` aufgerufen und in `domainName` gespeichert.<br><br>
 Zusätzlich wird `this.state.domainName` weiter unten im Code `<Inputfield/>` zugewiesen, damit der Wert von diesem Eingabefeld für unsere Zwecke verwendet wird.<br><br>
In der r`enderTableData()` Funktion wird schließlich der Wert des Eingabefelds mit `url={domain.domainName}` der Tabelle hinzugefügt.
