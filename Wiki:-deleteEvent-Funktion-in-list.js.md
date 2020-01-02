Die `deleteEvent` Funktion befindet sich in list.js und hat die Aufgabe, eine Zeile aus der Tabelle zu löschen. Sie arbeitet mit dem Parameter `index`. 

### const copyRowArray = Object.assign([], this.state.domains);
Zuerst wird eine lokale Variable `const copyRowArray` deklariert. Die Werte des aktuellen States werden mithilfe von `Object.assign([], this.state.domains)` in `copyRowArray`kopiert und ihr zugewiesen. 
In `Object.assign([], this.state.domains)` steht der erste Parameter für das Zielobjekt, in dem die Werte kopiert werden. In dem Fall heißt `[]`, dass die Werte in ein leeres Array kopiert werden. 
Der zweite Parameter ist die Quelle, also woher die Werte herkommen. Hier ist es `this.state.domains`. 

***

### copyRowArray.splice (index, 1);
Als nächstes bezweckt `copyRowArray.splice (index, 1)`, dass vorhandene Elemente aus dem Array entfernt bzw. neue Elemente hinzugefügt werden. Der Parameter `index` sagt, ab welchem Element das Array geändert werden soll.
Der Parameter `1` zeigt, wie viele Elemente entfernt werden, bei uns ist es ein Element. Zusammenfassend: Durch diese Funktion wird genau das Element enfernt, welches die `index` hat.

***

### this.setState({domains : copyRowArray})
Nun wird der State mit Hilfe von `this.setState()` geupdatet. Dabei wird der _property_ `domains` die Werte von `copyRowArray` zugewiesen.

***

### delete={this.deleteEvent.bind(this, index)}
In der renderTableData() wird in dem Component `<Row/>` der _props_ `delete` definiert. Er ruft die Funktion `deleteEvent()` auf und gibt ihre index weiter. `this.deleteEvent.bind(this, index)` ist nötig, da es sich hier um einen EventHandler handelt. Er verhindert, dass `this` _undefined_ bleibt. 

***

### onClick={props.delete}
In **row.js** ermöglicht `onClick={props.delete}`, dass die Zeile sich löscht, wenn man auf den Mülleimer klickt. Durch den Klick auf den Mülleimer wird der _props_ `delete` in **list.js** aufgerufen. 

