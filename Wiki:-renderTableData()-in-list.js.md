Die Funktion `renderTableData()` rendert die einzelnen Zeilen der Tabelle und gibt diesen in der `render()` Funktion aus.

***

`this.state.domains.map((domain, index)=>{})` benutzt als Parameter/Argument eine Funktion. Jedes Element des Arrays durchläuft diese Funktion und zum Schluss wird ein neuer Array zurückgegeben mit den veränderten Elementen, die die Methode durchlaufen sind. Die Methode benutzt als Parameter `domain` und `index`. Diese Parameter werden an jedes Element in der Array weitergegeben. 

***

Die Methode `return()`  zeigt, welcher Inhalt ausgegeben werden soll. In dem Fall soll der Component `<Row/>` gerendert werden. In `<Row/>` werden mehrere _props_ definiert:


`id={domain.id}` Der _props_ `id` wird deklariert und die Eigenschaften von `id` werden zugewiesen.


` url={domain.domainName}` Der _props_ `url` wird deklariert und die Eigenschaften von `domainName` werden zugewiesen.


 `availability={domain.domainAvailability}` Der _props_ `availability` wird deklariert und die Eigenschaften werden von domainAvailability zugewiesen.


 `checked={domain.timeChecked}` Der _props_ `checked` wird deklariert und die Eigenschaften von timChecked werden zugewiesen.


 `added={domain.timeAdded}` Der _props_ `added` wird deklariert und die Eigenschaften von timeAdded werden zugewiesen.


 `delete={this.deleteEvent.bind(this, index)}` siehe [deleteEvent()](https://github.com/Cinzya/domain-monitor/wiki/Wiki:-deleteEvent-Funktion-in-list.js)




