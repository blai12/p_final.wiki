Per mi les parts més importants de la implementació és bàsicament l'script de "game_mode_2.js" que tracta tot el mode 2. Les altres parts del videojoc ja han estat implementades a altres pràctiques o bé pel professor. Per això he fet com un breu resum de les parts més rellevants de l'archiu "game_mode_2.js".

Variables i inicialització:

- json: És una variable que obté el contingut emmagatzemat a la clau "config2" de l'objecte localStorage. Si no hi ha cap valor emmagatzemat, s'assigna un valor per defecte en format JSON. Aquesta variable conté la configuració del joc.
- options_data: És un objecte que emmagatzema les dades parsejades del contingut de json. Conté les dades de configuració del joc com el nivell, la dificultat i el progrés actual del jugador.

Classe GameScene:

- Aquesta classe és una escena del framework Phaser, la qual es fa servir per gestionar la lògica del joc.

Propietats de la classe:
· username: Emmagatzema el nom d'usuari obtingut de la clau "username" de l'objecte sessionStorage.

· cards: Emmagatzema un grup estàtic de sprites de cartes.

· firstClick: Emmagatzema la referència a la primera carta clicada pel jugador.

· score: Emmagatzema la puntuació del jugador.

· correct: Emmagatzema el nombre de parelles correctes trobades pel jugador.

· dificulty: Emmagatzema la dificultat del joc obtinguda de options_data.

Mètodes de la classe:

· preload(): Es fa servir per carregar les imatges necessàries per al joc. Carrega les imatges amb noms com "back", "cb", "co", etc.

· create(): Es crida després de preload() i s'encarrega de crear l'escena del joc.
- Generació de les cartes: Es decideix el nombre de cartes i s'ordenen aleatòriament.
- Es defineix el color de fons de la càmera principal.
- Es creen les imatges de les cartes a la posició adequada en funció del nombre de cartes.
- Es crea el grup estàtic de sprites de les cartes.
- S'estableix un temps d'espera abans de mostrar les cartes per un període determinat.
 -Es defineix l'interactivitat de les cartes i s'afegeix un esdeveniment 'pointerup' per gestionar les accions del - jugador.
- Es gestionen les accions segons les parelles de cartes clicades pel jugador.
- Si les cartes no formen una parella correcta, es redueix la puntuació i s'habiliten les cartes de nou.
- Si les cartes formen una parella correcta, s'incrementa el comptador de parelles correctes.
- Si la puntuació és inferior o igual a zero, es mostra un missatge de "Game Over" i s'emmagatzema la partida actual en un ranking.
- Si s'han trobat totes les parelles correctes, es mostra un missatge de nivell completat i s'actualitzen les dades de configuració del joc per passar al següent nivell o dificultat. A continuació, es recarrega la pàgina de joc (game2.html).