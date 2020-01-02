Die Funktion `renderTableData()` rendert die einzelnen Zeile der Tabelle und gibt diesen in der `render()` Funktion aus.

<p>` this.state.domains.map((domain, index)=>{})` benutzt als Parameter/Argument eine Funktion. Jedes Element des Arrays durchläuft diese Funktion und zum Schluss wird ein neuer Array zurückgegeben mit den veränderten Elementen, die die Methode durchlaufen sind. Die Funktion benutzt als Parameter `domain` und `index`. Diese Parameter werden an jedes Element in der Array weitergegeben. 
</p>

<p> Die Methode `return()`  zeigt, welcher Inhalt ausgegeben werden soll. In dem Fall soll der Component `<Row/>` gerendert werden. In `<Row/>` werden mehrere _props_ definiert.
`id={domain.id}` Die Variable `id` wird deklariert und die Eigenschaften von `id` zugewiesen
` url={domain.domainName}` Die Variable `url` wird deklariert und die Eigenschaften von `domainName` zugewiesen
 `availability={domain.domainAvailability}` Die Variable `id` wird deklariert und die Eigenschaften von domainAvailability zugewiesen
 `checked={domain.timeChecked}` Die Variable `checked` wird deklariert und die Eigenschaften von timChecked zugewiesen
 `added={domain.timeAdded}` Die Variable `added` wird deklariert und die Eigenschaften von timeAdded zugewiesen
 `delete={this.deleteEvent.bind(this, index)}` siehe ['deleteEvent()'](https://github.com/Cinzya/domain-monitor/wiki/Wiki:-deleteEvent-Funktion-in-list.js)
</p>



