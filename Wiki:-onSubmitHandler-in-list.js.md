Der `onSubmitHandler(event)` ist das Event, bei welchem die eingegebene Domain überprüft werden soll. Sie wird bei dem Klick auf den Hinzufügen Button ausgelöst, welcher sich in input-field.js befindet.

`event.preventDefault();`
Durch **event.preventDefault();** wird verhindert, dass die Standardaktion der onSubmitHandler Funktion nicht wie gewohnt ausgeführt werden soll, wenn das Ereignis nicht explizit behandelt wird. Das ist nötig, dass das Formular in input-field.js nicht übermittelt wird, sobald der Submit-Button "Hinzufügen" geklickt wird.


`fetch( "https://domain-availability-api.whoisxmlapi.com/api/v1?apiKey=" + this.state.apiKey + "&domainName=" + this.state.domainName, {`
Durch die fetch Abfrage an den Link mit den zuvor definierten States (apiKey und domainName) wird überprüft, ob die eingegebene Domain bereits vergeben oder noch verfügbar ist. Hierzu muss der Link als Ziel angegeben werden, und mit den States, welche jede Abfrage unterschiedlich sind, kombiniert werden. Das heißt der Link wird aufgeschlüsselt, in die Bereiche, die sich ändern. So sind `this.state.apiKey` und `this.state.domainName` immer an der selben Stelle des Links zu finden. Der Zusatz `"&domainName="` ist ein String, welcher sich immer an der selben Stelle innerhalb des Links befindet. Somit wird dieser benötigt, damit der Client genau weiß, auf welchen Server er zugreifen muss.

`method: 'GET',`
Durch diese Methode der fetch Abfrage wird festgelegt, wie die fetch Abfrage aussehen soll. Mit **GET** geben wir an, dass der Client die Informationen beim Server abfragt und die Ergebnisse an den Client zur weiteren Verwendung übermittelt. 

`.then(response => {return response.json();`
Damit die Daten richtig übermittelt und gespeichert werden können, werden sie in eine JSON Datei übertragen.

`.then(responseData => {`
Die Informationen werden in der Variable **responseData** gespeichert.

`this.addData(responseData.DomainInfo);`
Damit die Informationen, welche nun in responseData gespeichert sind, genutzt werden können, müssen die Daten in den jeweiligen States gespeichert werden. Dazu muss responseData mit den States verknüpft werden. Dies geschieht mit der addData Funktion. 
**DomainInfo** ist das JSON Objekt, welches den Domain Namen und die Domain Availability enthält.

// ?
this.domainName = this.state;

`const newDomain = '';`
Damit das Domain Eingabefeld wieder geleert werden kann, wird eine neue Konstante namens **newDomain** definiert, welche einen leeren String enthält. 

`this.setState({domainName: newDomain});`
Dabei wird der State dieser newDomain Konstante mit **this.setState** neu gesetzt. Die Property domainName hat so die neue Konstante newDomain als State.       

       