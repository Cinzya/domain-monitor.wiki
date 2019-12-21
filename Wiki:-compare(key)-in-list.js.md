# compare(key)
befindet sich in list.js

`  compare(key) {` Kopf der Funktion namens **compare**, die mit dem Parameter **key** arbeitet.

 `        return function innerSort(a, b) {` **return** heißt, dass etwas zurückgeliefert wird. Das ist in diesem Fall die **function innerSort(a,b)**, also eine Funktion namens **innerSort**, die mit den Parametern **a** und **b** arbeitet.

`            if (!a.hasOwnProperty(key) || !b.hasOwnProperty(key)) { return 0; } `
In der innerSort-Funktion wird zunächst eine If-Abfrage gestellt, bei der zwei Werte (a und b) angeschaut werden.
Mit der Methode **.hasOwnProperty(key)** wird geschaut, ob es ein Attribut namens **key** in einem Objekt gibt. Der Rückgabewert von .hasOwnProperty ist ein boolescher Wert, also entweder true (gibt es) oder false (gibt es nicht).
Hier wird das auf die **Objekte a und b** bezogen.
Durch das Ausrufezeichen **(Negation) vor a.hasOwnProperty(key)** wird, wenn das Attribut "key" in dem Objekt a oder b gefunden wird, insgesamt false ausgegeben.
Der **Operator ||** schaut sich die Ergebnisse von den jeweiligen **Argumenten** in der if-Klammer an und überprüft diese. || steht für ODER und ergibt **true, wenn mindestens eines der Argumente true** ist. Hier soll also überprüft werden, ob es das Attribut "key" in mindestens einem der Objekte nicht gibt (da dann ja unsere Argumente true sind).
**Wenn dem so ist**, wird die **if-Anweisung ausgeführt**, die daraus besteht, dass **0 zurückgegeben** wird.

`const varA = (typeof a[key] === 'string')`
Hier wird mit const varA die **Konstante varA** deklariert.
`(typeof a[key] === 'string')`
Mit dem **typeof-Operator** wird ein String zurückgegeben, der den **Typ des Operanden** beschreibt.
Das ist in desem Fall auf **a[key]** bezogen. a steht für das Objekt, und [key] für das Attribut "key" des Objekts.
Mit typeof a[key] wird zurückgegeben, **welcher Typ das Attribut "key" des Objekts a ist**.
Mit **===** wird das **Ergebnis von typeof a[key] mit 'string' verglichen**, es wird also geprüft, ob es sich um ein Attribut vom Typ 'string' handelt.
