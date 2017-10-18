# 1) Aggiunte immagini di riferimento
* Creo un piano attraverso la finestra create/plane, riduco i segmenti a 1 per altezza e larghezza. Attraverso il comando rotate (shortcut E) ruoto il piano tenendo premuto shift (clono il piano) per ottenere gli altri due piani ortogonali.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/1.Piani%20ortogonali%20tra%20loro.PNG)
* Apro la material board (shortcut M) e creo tre materiali standard a cui assegno le tre immagini di riferimento. Successivamente assegno il materiale (al quale è assegnata una bitmap) al piano selezionato (click dx sul materiale/assign material to selection-).
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/1.Slate%20material%20editor.PNG)
* Seleziono tutti e tre i piani e click dx/object properties/interactivity-freeze e tolgo la spunta "show frozen in grey". In questo modo i piano congelati non saranno più selezionabili.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/1.Freeze.PNG)

# 2) Forma base
* Ho ricalcato la forma della boccetta di profumo partendo da una ellisse
1. create/shape/ellipse
2. clickdx/convert to/editable poly
* Ho spostato poi i vertici (move,W) in modo che ricalchino perfettamente la forma
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/2.Ricalco%20forma%20base.PNG)
# 3) Solido iniziale
* Dalla forma base (plane) attraverso la modalità "border" e i comandi shift+move (sull'asse delle y) ho "estruso la forma base".
* Aggiunto loop orizzontali con il comando edit/swift loop
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/3.%20Forma%20base%2C%20edit%20swift%20loop.PNG)
* In prossimità della separazione tra tappo e bottiglia ho aggiunto loop ravvicinati per poter fare la parte rientrante attraverso il comando "scale" nella modalità "edge".
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/3.%20scalo%20per%20stacco%20tra%20tappi.PNG)
# Tappo
* Ho creato una nuova forma cilindrica e l'ho posizionata sopra il primo oggetto (lo spostamento poteva essere fatto più velocemente attivando gli snap, shortcut "s" da tastiera). Per creare il cilindro: create/geometry/standard primitives/cylinder.
* Stesso procedimento per la creazione della sfera.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/4.%20cilindro%20e%20sfera.PNG)
# 5) Smusso angoli vivi e completamento tappo
* Per smussare gli spigoli vivi della parte di vetro della boccetta ho aggiunto dei loop (swift loop) verticali in prossimità degli spigoli, molto vicini tra loro (per avere un effetto smusso poco accentuato)
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/5.%20Angoli%20smussati.PNG)
* Per rendere la sfera più vicina alla realtà ho scalato i loop nella modalità edgee e mosso i vertici.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/5.%20Scalo%20i%20loop%20della%20sfera%20per%20avvicinarmi%20alla%20forma%20reale.PNG)
# 6) Curvatura del solido di base
*Attraverso il movimento di edges e polygons sull'asse delle x modello la curva della boccetta di profumo. Per rendere più facile l'azione mi sono spostato nella front view.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/6.%20Move%20polygon%20per%20modellare%20la%20curva.PNG)
# 7) Completamento curvatura e rimozione fondo
* completare la modellazione della forma attraverso continui move (rendere la curva come nell'immagine di riferimento)
* Ho rimosso la base perché deve essere modellata in modo diverso. Per farlo ho selezionato il poligono e ho premuto delete da tastiera.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/7.%20completamento%20forma%2C%20rimozione%20base%20(delete%20polygon).PNG)
# 8) Stacco tappo
* Attraverso la selezione degli edges da staccare e il comando "detach" ho staccato il tappo dalla boccetta. (seleziono e poi poi premo W da tastiera per muovere sull'asse z il tappo).
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/8.%20detach%20del%20tappo.PNG)
# 9) Creazione spruzzino
* Sono partito da un cilindro e ho smussato gli spigoli aggiungendo loop vicini tra loro. L'anello è statp creato aggiungendo 5 loop vicini tra loro e selezionando i 3 centrali per poi scalarli.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/9.%20spruzzino%20scale.PNG)
# 10) Creazione del buco sullo spruzzino
* Per creare il buco ho seguito i seguenti passaggi:
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/CREAZIONE%20BUCO%20polygon.JPG)
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/CREAZIONE%20BUCO%20tesselate.JPG)
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/CREAZIONE%20BUCO%20paint%20connect.JPG)
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/CREAZIONE%20BUCO%20chamfer.JPG)
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/CREAZIONE%20BUCO%20extrude.JPG)

# 11) Fondo
* Avevo cancellato il fondo precedentemente. 
Nella modalità border scalo due volte verso l'interno della boccetta tenendo premuto shift. Successivamente uso il comando collapse per chiudere il fondo.
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/11.%20fondo%20scale%20e%20move.PNG)
# Attivazione nurms
![](https://github.com/emanuelvaetisi/labmod17_ex1/blob/master/img/tutorial/12.nurms%20attivi.PNG)