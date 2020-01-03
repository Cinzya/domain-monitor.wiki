Der `onSubmitHandler(event)` ist das Event, bei welchem die eingegebene Domain überprüft werden soll. Sie wird bei dem Klick auf den Hinzufügen Button ausgelöst, welcher sich in input-field.js befindet.

`event.preventDefault();`
Durch **event.isDefaultPrevented ()** wird ermittelt, ob diese Methode von einem Ereignishandler aufgerufen wurde, welcher durch dieses Ereignis ausgelöst wurde. Diese wird benötigt, damit das Default Event der Methode nicht greift, das heißt, es wird durch diese Methode kein Formular übermittelt.


`console.log(this.state);`
Als nächstes werden mit  **console.log(this.state);** die State-Werte auf der Konsole ausgegeben.

`fetch( "https://domain-availability-api.whoisxmlapi.com/api/v1?apiKey=" + this.state.apiKey + "&domainName=" + this.state.domainName, {`
Durch die fetch Abfrage an den Link mit den zuvor definierten States (apiKey und domainName) wird überprüft, ob die eingegebene Domain bereits vergeben oder noch verfügbar ist. 

`method: 'GET',`
Durch diese Methode der fetch Abfrage wird festgelegt, wie die fetch Abfrage aussehen soll. Mit GET geben wir an, dass der Client die Informationen beim Server abfragt und die Ergebnisse an den Client übermittelt. 

`.then(response => {return response.json();`
Damit die Daten richtig übermittelt und gespeichert werden können, werden sie in eine JSON Datei übertragen.

`.then(responseData => {console.log(responseData);`
Die Informationen werden in der Variable responseData gespeichert und durch **console.log(responseData);** in der Konsole ausgegeben.

`this.addData(responseData.DomainInfo);`
Damit die Informationen, welche nun in responseData gespeichert sind, genutzt werden können, müssen die Daten in den jeweiligen states gespeichert werden. Dazu muss responseData in die States geschrieben werden. Dies geschieht mit der addData Funktion. DomainInfo ist das JSON Objekt, welches den Domain Namen und die Domain Availability enthält.

`console.log(this.state.domains);`
Der State wird erneut auf der Konsole ausgegeben.

// ?
this.domainName = this.state;

`const newDomain = '';`
`this.setState({domainName: newDomain});`
Damit das Domain Eingabefeld wieder geleert wird, wird eine neue Konstante namens newDomain definiert, welche einen leeren String enthält. Hierbei wird der State dieser mit **this.setState** neu gesetzt. Die Property domainName hat so die neue Konstante newDomain als State.       

       