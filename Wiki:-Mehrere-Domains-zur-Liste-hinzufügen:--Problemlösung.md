
***

# **Was ist bei uns schiefgelaufen?**
Wir haben versucht mehrere Domains zur Liste hinzuzufügen, indem wir `push()` verwendeten, da diese Methode neue Elemente zu einem Array hinzufügt. Allerdings hat das nicht funktioniert, die erste Domain in der Liste wurde weiterhin durch den neuen Aufruf überschrieben. 

# **Lösungsversuche mit `setState()`**
Es hat sich herausgestellt, dass `push()` nicht die richtige Lösung war, um mehrere Domains zur Liste hinzuzufügen. React schaut sich den State einmal am Anfang an und rendert die Seite. Wenn man den State später ändern will, muss man das explizit sagen, da sonst zwar die neuen Infos im State stehen, aber nicht neu auf die Seite gerendert werden. Um den neuen State auf die Seite zu rendern, verwendet man `setState()`. <br>
Deswegen versuchten wir `setState()` zu verwenden. Hierzu benutzten wir die Methode `concat()`, die das Array des alten States mit dem Array des neuen States verbinden sollte. Man konnte nun durch Klicken des hinzufügen-Buttons mehrere Zeilen hinzufügen, allerdings waren diese leer. Das lag daran, dass wir leeren Inhalt eingefügt haben. Die `responseData`, die wir von dem `fetch`-Aufruf bekommen wird in die `addData`-Funktion anstelle von `(toAdd)` eingegeben. Der Parameter `toAdd` ist wiederum in der Variable `let domains` als Array `[toAdd]` gespeichert. Deswegen muss man beim festlegen des Inhalts die Variable `let domains` in `setState()` hinter `concat()` mit `domains` ansprechen, da diese unseren gewünschten Inhalt enthält. <br>