Das Component InputField enthält das Eingabefeld für die Domain Abfrage.

`export const InputField = (props) => (`
Hier wird mit **export const InputField** das Component InputField erstellt und gleichzeitig exportiert. Durch diese Schreibweise fällt der export unten in dem Component Code weg. 
Durch die Zuweisung mit **= (props)** teilen wir InputField mit, dass Eigenschaften mit in dieses Component eingebunden werden sollen. 

`<form className="domain-eingabe"`
Innerhalb des Components wird ein Formular mit JSX Attributen erstellt. Diesem weisen wir die Klasse **className="domain-eingabe"** zu, um dieses in index.css genauer definieren zu können.

`onSubmit={(event)=> {props.Submit(event)}}>`
Das Formular enthält ein Event namens onSubmit, welches auf die Eigenschaften (props) des Submit events in list.js zugreift. Diese Eigenschaften werden durch **{props.Submit(event)}** angesprochen. Das Target hierfür ist das JSX Attribut "Submit" in list.js, welches den onSubmitHandler enthält.

`<input type="text" id="eingabefeld" placeholder="Geben Sie hier Ihre Wunschdomain ein"`
Das Formular beinhaltet zudem ein Input Tag, welches als Textfeld definiert wird. Dieser besitzt die ID **id="eingabefeld"**, welche in index.css genauer definiert wird und den Infotext **placeholder="Geben Sie hier Ihre Wunschdomain ein"**, welcher als Arbeitsanweisung dient.

`value={props.domainName} onChange={props.changeDomain}/>`
Der Wert dieses Textfelds wird mit **value={props.domainName}** den Eigenschaften von domainName zugewiesen. Das Target hierfür ist das JSX Attribut "domainName" in list.js, welches den State "domainName" enthält.
Zudem besitzt dieser Input Tag eine Variable namens "onChange". Dieser werden ebenfalls mit **{props.changeDomain}** Eigenschaften zugewiesen, welche auf das JSX Attribut "onChange" in list.js zugreifen. Dieses enthält den changeDomainHandler.

`<input type="submit" className="button" value="Hinzufügen"/>`
Das Formular enthält ein zweites Input Tag, welches als Button definiert wird. Dieses wird durch eine Klasse mit **className="button"** gekennzeichnet, welche im index.css genauer definiert wird. Außerdem wird dem Tag mit **value="Hinzufügen"** der Wert "Hinzufügen" gegeben, und damit dem User mitgeteilt, was der Button macht.

Zudem enthält InputField keine render Methode, da dieses Component in list.js gerendert wird. Es ist somit ein Child Component von list.js.