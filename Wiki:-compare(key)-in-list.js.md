# compare(key)
befindet sich in list.js


`  compare(key) {` Kopf der Funktion namens **compare**, die mit dem Parameter **key** arbeitet. In "key" kann das eingesetzt werden, nach dem wir die Objekte im Array unterscheiden bzw. sortieren wollen.

 `        return function innerSort(a, b) {` **return** heißt, dass etwas zurückgeliefert wird. Das ist in diesem Fall die **function innerSort(a,b)**, also eine Funktion namens **innerSort**, die mit den Parametern **a** und **b** arbeitet. a und b sind die Elemente im Array, die miteinander verglichen werden.

`            if (!a.hasOwnProperty(key) || !b.hasOwnProperty(key)) { return 0; } `
In der innerSort-Funktion wird zunächst eine If-Abfrage gestellt, bei der zwei Werte (a und b) angeschaut werden.
Mit der Methode **.hasOwnProperty(key)** wird geschaut, ob es ein Attribut namens **key** in einem Objekt gibt. (Bspw. ob die Objekte das Datenfeld "domainName" besitzen). Hier wird das auf die **Objekte a und b** bezogen.
Durch das Ausrufezeichen **(Negation) vor a.hasOwnProperty(key)** wird, wenn das Attribut "key" in dem Objekt a oder b gefunden wird, insgesamt false ausgegeben.
Der **Operator ||** schaut sich die Ergebnisse von den jeweiligen **Argumenten** in der if-Klammer an und überprüft diese. || steht für ODER und ergibt **true, wenn mindestens eines der Argumente true** ist. Hier soll also überprüft werden, ob es das Attribut "key" in mindestens einem der Objekte nicht gibt (da dann ja unsere Argumente true sind).
**Wenn dem so ist**, wird die **if-Anweisung ausgeführt**, die daraus besteht, dass **0 zurückgegeben** wird. Damit ändert sich die Anordnung der Objekte nicht.

`const varA = (typeof a[key] === 'string')`
Hier wird mit const varA die **Konstante varA** deklariert.
`(typeof a[key] === 'string')`
Mit dem **typeof-Operator** wird ein String zurückgegeben, der den **Typ des Operanden** beschreibt.
Das ist in desem Fall auf **a[key]** bezogen. a steht für das Objekt, und [key] für das Attribut des Objekts, nach dem wir die Objekte des Arrays vergleichen bzw. sortieren wollen.
Mit typeof a[key] wird zurückgegeben, **welcher Typ das Attribut, das wir mit key auswählen können, des Objekts a ist**.
Mit **===** wird das **Ergebnis von typeof a[key] mit 'string' verglichen**, es wird also geprüft, ob es sich um ein Attribut vom Typ 'string' handelt.
(So wird bspw. überprüft, ob domainName vom Typ String ist.)

` ? a[key].toUpperCase() : a[key];`
? if, : else bezieht sich auf die vorherige Zeile, also ob es sich bei dem zu überprüfenden Attribut um einen String-Typen handelt.
Wenn dem so ist, dann wird **a[key].toUpperCase()** ausgeführt: Der **String von a[key]**, also das Attribut, nach dem wir sortieren, wird durch .toUpperCase in **Großbuchstaben ausgegeben**. Die Ausgabe in Großbuchstaben wird gemacht, damit Groß- und Kleinschreibung der Objekte beim sortieren ignoriert wird.
(So wird bspw. "www.google.de" als "WWW.GOOGLE.DE" ausgegeben.)
Wenn es sich nicht um einen String Typen handelt, wird nichts mit dem Attribut gemacht.
Die Konstante **varA ist somit entweder der String in Großbuchstaben**, oder, wenn es sich beispielsweise nur um Zahlen handelt, der **Inhalt des Attributs**.
Selbiges wird für ein anderes Objekt b gemacht, nur wird hier die Konstante varB angesprochen: `const varB = (typeof b[key] === 'string') ? b[key].toUpperCase() : b[key];`.

`let comparison = 0;`
Hier wird eine lokale Variable namens **comparison auf 0** gesetzt, mit 0 wird noch nichts an der Reihenfolge des Arrays geändert.

`if (varA > varB) { comparison = 1;}`
Die Konstanten varA und varB werden miteinander verglichen. Wenn **varA größer als varB** ist, wird **comparison auf den 1** gesetzt. Mit comparison = 1 wird varA auf einen höhreren Index als varB gesetzt, also kommt varB jetzt als als erstes in der Reihenfolge.
 
`else if (varA < varB) { comparison = -1;}`
Wenn **varA nicht größer als varB ** ist, wird **comparison auf -1** gesetzt. Mit comparison = -1 wird der Index von varA auf einen niedrigeren Wert als den des Index von varB gesetzt. Dadurch kommt varA in der Reihenfolge jetzt als erstes.

Es werden die Fälle (varA > varB) und (varA < varB) geprüft. Für denn Fall, dass **varA gleich varB** ist, ändert sich der Wert von comparison nicht und bleibt auf dem Anfangswert von 0.

`return comparison`
Am Ende der Funktion wird der **Wert von comparison zurückgeliefert**.


***

compare(key) ist dafür da, um Elemente eines Arrays (das sind bei unserem Domainmonitor die Domains im domains-Array, die in der Liste angezeigt werden) zu sortieren. Sortiert werden kann nach verschiedenen Eigenschaften, die als Parameter (key) in die Funktion eingesetzt werden müssen.
comparison ist die Variable, die angibt, wie sich die Anordnung der beiden Elemente im Array ändern.


Die compare(key)-Funktion wird in der render-Methode von list.js verwendet, um es zu ermöglichen, dass die Domains in der Tabelle nach unterschiedlichen Werten wie domainName, domainAvailability, timeChecked oder timeAdded sortiert werden.