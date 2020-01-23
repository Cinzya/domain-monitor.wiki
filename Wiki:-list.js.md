Das Component List enthält die Hauptlogik unseres Projektes. 
Die Dokumentationen zu den einzelnen Methoden werden demnach aufgeteilt.
Dieses Wiki konzentriert sich auf die Render Methode.

`render() {`
Die Render Methode signalisiert React, dass dieses Component gerendert, also ausgegeben werden soll. Es ist die einzig nötige Methode innerhalb eines React Components.

`return (`
In der nachfolgenden **return () {}** Methode wird festgelegt, welcher Inhalt innerhalb des Components gerendert werden soll. Hierfür ist zudem ein Div-Container notwendig, da jeweils nur ein Tag gerendert werden kann. Sollen mehrere Elemente gerendert werden, müssen diese in einen Container gepackt werden.

`<div className="column-right">`
Damit der Inhalt von List auf der rechten Seite der Website ausgegeben wird, wird dem umgebenden Div-Container eine Klasse namens **className="column-right"** gegeben. Diese Klasse wird in index.css genauer definiert.

`<div className="logo">`
 `<h1><span>Domain</span> <span>Monitor</span></h1>`
  `<img src={logo}`
    `alt="Logo"/>`
`</div>`
Hier wird das Logo mit Bild eingebunden.

`<InputField domainName={this.state.domainName} changeDomain={this.changeDomainHandler} Submit={this.onSubmitHandler}/>`
Hier wird das Component InputField gerendert. Zusätzlich werden in dem Component die Eigenschaften/Funktionen/States in JSX Attribute gespeichert. Auf diese greift input-field.js zu.

`<div className="domain-liste">`
Ein Div-Contaienr mit der Klasse **className="domain-liste"**, um im index.css genauer arbeiten zu können.

`<div className="table-scrollable">`
Ein Div-Contaienr mit der Klasse **className="table-scrollable"**, um im index.css genauer arbeiten zu können.

`<table>`
 `<tbody>`
  `<tr>`
    `<th className="symbole">Einstellungen</th>`
    
`<th> <button onClick={() => {`
In der Tabelle wird ein Button eingefügt mit einer onClick Funktion.

`const sorted = this.state.domains.sort(this.compare("domainName"));`
Diese Funktion enthält die Constante "sorted", welche Eigenschaften zugewiesen werden. Mit **this.state.domains.sort** wird der State domains (sort) angesprochen. Der Parameter dieses States ist die compare Funktion, welche sich mit **(this.compare("domainName"))** auf den String "domainName" bezieht. Die sort() Methode sortiert die Elemente des Arrays in-place und gibt das Array zurück. 

`this.setState({`
  `domains: sorted`
    `});`
Danach wird der State neu definiert. Mit **domains: sorted** weisen wir dem Array "domains" die Constante "sorted" zu.

Dieser Vorgang wird für jede Spalte der Tabelle vorgenommen. Domain (domainName) - Status (domainAvailability) - zuletzt geprüft (timeChecked) - hinzugefügt (timeAdded).

`{this.renderTableData()}`
Hier wird die funktion renderTableData gerendert.

`export default List;`
Mit **export default List;** wird zuletzt das Component exportiert. Dies ist innerhalb der React Syntax notwendig, da alle Components in App.js imporotiert und von dort gesammelt ausgegeben werden. Woraus unsere Website besteht.