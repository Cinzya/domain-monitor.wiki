row.js ist dafür zuständig, eine einzelne Zeile der Tabelle anzuzeigen.

`export const Row = (props) => (`
mit export const Row wird Row für andere Components (hier List) importierbar gemacht, da Row ja exportiert wird. Das ist notwendig, damit die Components darauf zugreifen können.
Row ist eine Funktion mit dem Parameter props. Mit props werden Daten/States aus anderen Components (hier List) an andere Components (hier Row) weitergegeben.
JSX-Attribute speichern die Namen für die zugehörigen Daten oder Funktionen, die von dem Row-Component bspw. aufgerufen werden sollen. Beim Domain Monitor passiert das in der renderTableData()-Funktion:

                <Row
                    id={domain.id}
                    url={domain.domainName}
                    availability={domain.domainAvailability}
                    checked={domain.timeChecked}
                    added={domain.timeAdded}
                    delete={this.deleteEvent.bind(this, index)} />

Hier wird auf ein einzelnes Element im domains-Array (domain) zugegriffen und die einzelnen gespeicherten Werte dieses Elements aufgerufen.
Für delete wird ein deleteEvent aufgerufen.

   ` <tr key={props.id}>`
tr steht für table-row, definiert also die eine Zeile der Tabelle. Sie erhält das Attribut key, welches den Wert {props.id} annimmt, also die id des Domain-Elements aus dem Domains-Array.

`<td><img src={zahnrad} alt="Zahnradbutton für Einstellungen"/></td>` In diesem Tabellenfeld ist das Bild eines Zahnrads eingebunden.

`<td>{props.url}</td>` In diesem Feld wird die URL der überprüften Domain angezeigt.

`<td><span className={props.availability}>{props.availability}</span></td>` In diesem Feld wird die Verfügbarkeit der überprüften Domain angezeigt. Hier wird zweimal auf {props.availability} zugegriffen, da die CSS-Klasse für dieses span-Element auch von der Verfügbarkeit der Domain abhängt. Das ist wichtig, damit sich die Farbe des Elements je nach Verfügbarkeit anpassen kann, was im CSS definiert ist.

`<td>{props.checked}</td>` In dieser Zelle wird angezeigt, wann die Domain das letzte Mal überprüft wurde.

` <td>{props.added}</td>` In dieser Zelle wird angezeigt, wann die Domain der Liste hinzugefügt wurde.

        <td>
            <form>
                <input onClick={props.delete} type="image" src={muelleimer} alt="Mülleimer als Button"/>
            </form>
         </td>
Diese Zelle ist für das Löschen der Domains in der Liste zuständig. Hier wird in der Tabellenzelle der Mülleimer abgebildet.

`input onClick={props.delete} type ="image"` -> Bei einem Klick auf ein Bild, also in diesem Fall dem Mülleimer, wird die onClick-Funktion {props.delete} aufgerufen. {props.delete} wird in der renderTableData-Funktion mit der deleteEvent-Funktion verknüpft. Somit wird bei dem Klicken die deleteEvent-Funktion aufgerufen.

`    </tr>` Ende der Tabellenzeile.

`);` Ende der Row-Funktion.