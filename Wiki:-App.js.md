Das Component App.js beinhaltet die Applikation unseres Projektes.

**Zuerst werden die Components und das Stylesheet importiert:**

`import React, { Component } from 'react';`<br>
`import './App.css';` <br>
`import Navigation from './components/navigation';` <br>
`import List from './components/list';` <br>
`import Intro from './components/intro';`


Das App Component wird definiert:
`class App extends Component {}` 

Durch die Methode `render()` wird das Component gerendert und schließlich ausgegeben. 


`return()` gibt an, welcher Inhalt innerhalb des App Components gerendert werden soll. Es wird ein `<div></div>` mit der Klasse _App_ gerendert. Innerhalb dieses _div Containers_ wird das Component `<Navigation/>` gerendert und innerhalb eines _main Containers_ die Components `<Intro/>` und `<List/>` 

`export default App` exportiert das App Component