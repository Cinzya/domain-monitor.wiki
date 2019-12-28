Das Component Intro enthält die Beschreibung des Domain Monitors.
Das Component wird mit **class Intro extends Component {}** definiert. Innerhalb dieses befindet sich eine Methode namens **render() {}**, welche React signalisiert, dass deses Component gerendert, also ausgegeben werden soll. Es ist die einzig nötige Methode innerhalb eines React Components.

In der nachfolgenden **return () {}** Methode wird festgelegt, welcher Inhalt innerhalb des Intro Components gerendert werden soll. Hierfür ist zudem ein Div-Container notwendig, da jeweils nur ein Tag gerendert werden kann. Sollen mehrere Elemente gerendert werden, müssen diese in einen Container gepackt werden.

Damit der Inhalt des Intro Components auf der linken Seite der Website ausgegeben wird, wird dem umgebenden Div-Container eine Klasse namens **className="column-left"** gegeben. Diese Klasse wird in index.css genauer definiert.

`class Intro extends Component {`
    `render() {`
        `return(`
            `<div className="column-left">`
               
                `<h2>Was ist ein <br></br> Domain Monitor?</h2>`
                `<p>Domain Monitor ist ein Dienst, mit dem Benutzer den Registrierungsstatus von Domains überwachen`
                    `können. Der Service benachrichtigt Sie (per E-Mail, wenn überwachte Domains kurz vor dem Ablauf`
                    `stehen und ihren Status ändern. Mit Domain Monitor können Sie Ihre Domains im Auge behalten ... oder`
                    `die anderer! Ablaufdaten, Statusänderungen - geben Sie einfach die Domainnamen ein, die Sie`
                    `überwachen möchten, und das Tool benachrichtigt Sie laufend über wichtige Änderungen bei der`
                    `Registrierung. Dieser Dienst kann sechs wichtige TLDs überwachen: .com, .org,, info, .us, .net und`
                    `.biz.</p>`
                

            `</div>`
        `);`
    `};`
`}`

`export default Intro;`

Mit **export default Intro;** wird zuletzt das Component exportiert. Dies ist innerhalb der React Syntax notwendig, da alle Components in App.js imporotiert und von dort gesammelt ausgegeben werden. Woraus unsere Website besteht.