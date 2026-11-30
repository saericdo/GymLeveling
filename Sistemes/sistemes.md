## COMPOSICIÓ

En el nostre projecte, tenim diversos components:
Servidor web i aplicació: aquí és on tots els nostres clients podran consultar les missions, veure els rànquings, consultar dubtes amb l’equip tècnic, enviar suggeriments, etc.
Base de dades: aquí emmagatzemarem les dades dels nostres clients com dades personals (edat, altura, pes, nom) i dades de l’aplicació (com ratxa, monedes disponibles…)
Núvol: aquests dos sistemes estarien emmagatzemats en el núvol.
Hardware: Polseres i sistemes de detecció de persones.

## ESTRUCTURA

Hi ha components del nostre projecte que només es pot accedir dintre el sistema i hi ha d’altres que es poden fer fora d’ell.

Per exemple, el servidor web, l’aplicació, i la base de dades són components completament interns, ja que es relacionen entre ells i no tenen més connexions, el servidor web “aguanta” l’aplicació, i l’aplicació va directament relacionada amb la base de dades.

Altres components poden tenir relació amb accions externes als sistemes, uns exemples d’aquests podria ser la polsera, que el client utilitza per comprar recompenses accessibles en el gimnàs, o els sensors de màquina que et corregeixen la tècnica, per tant, va des de la màquina fins a l’aplicació passant per la polsera.


## ENTORN

Per parlar de l’entorn hem de definir 3 punts claus, que són:
Les persones que poden usar el sistema.
Les que utilitzen el sistema per un resultat.
Les que necessiten usar més d’un component del sistema.
Cada grup de persones té un punt clau diferent, el primer punt per exemple s’aplica a qualsevol client, ja que a tots els nostres clients els beneficia, i per això poden usar el sistema. El segon punt s’aplicaria més a clients competitius del nostre gimnàs, pel fet que utilitzen el sistema per obtenir un resultat, com pot ser aconseguir un top en un rànquing, alguna recompensa, etc. també s’aplicaria a la gent que ens allotja els servidors pel fet que allotgen el nostre sistema amb l’objectiu de guanyar diners. I després estan les persones que necessiten fer servir més d’un component del sistema, que serien els administradors, i la gent que treballa a millorar i administrar el nostre sistema, pel fet que necessiten accés a bàsicament totes les parts del sistema en les que treballen.
![Una imatge esquema del sistema GymLeveling](SistemaGymLeveling.png)
