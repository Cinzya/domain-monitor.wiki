Im Navigation-Component, der sich in navigation.js befindet, wird der Footer des Domainmonitors abgebildet. Dieser besteht aus einem Link zum Datenschutz und dem Impressum.

`render() {` Die render()-Methode im Navigation-Component ist dafür verantwortlich, den Inhalt des Components auszugeben.

`return(` enthält den Inhalt dessen, was ausgegeben werden soll.

            <footer>
                <ul>
                    <li>Datenschutz</li>
                    <li>Impressum</li>
                </ul>
                <div className="clear"></div>
            </footer>
        );
    };

Die Links zu Datenschutz und Impressum befinden sich in einer ungeordneten Liste (<ul> <li>) im Footer (<footer>). Nach der ungeordneten Liste erscheint ein div-Element der Klasse "clear" (<div className="clear">), womit im CSS das float der ungeordneten Liste aufgehoben werden kann.


