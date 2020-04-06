# Comando SQ-Inner-Join.

La query:

`SELECT Title, Name FROM albums INNER JOIN artists ON artists.ArtistId = albums.ArtistId;`

Una Inner Join crea una nuova tabella combinando i valori scelti nella SELECT delle due tabelle di partenza.
In questo voglio prendere l'attributo **Title** dalla tabella albums e l'attributo **Name** dalla tabella artists.
La query compara ogni riga della tabella albums con ciascuna riga della tabella artists cercando di soddisfare la regola di confronto definita(artists.ArtistId = albums.ArtistId;).

Quindi otteniamo come risultato in un unica tabella il titolo dell'album e il nome dell'artista.

![](https://github.com/OfficineArduinoTorino/ITS-IoT-2019-2021/blob/master/img/toscano1.png)


Codice:
`[{"id":"16a807f4.c9d5c8","type":"ui_dropdown","z":"cfffaac2.389ae","name":"","label":"Ordered By","tooltip":"","place":"Select an option","group":"eb94fcb3.ed22b8","order":2,"width":0,"height":0,"passthru":true,"options":[{"label":"Title","value":"Title","type":"str"},{"label":"Name","value":"Name","type":"str"}],"payload":"","topic":"S2","x":120,"y":500,"wires":[["c86f30.85d3d0d"]]},{"id":"eb94fcb3.ed22b8","type":"ui_group","z":"","name":"Other-UI","tab":"5d567f22.276ca8","disp":true,"width":"6","collapse":false},{"id":"5d567f22.276ca8","type":"ui_tab","z":"","name":"Other DB","icon":"dashboard","disabled":false,"hidden":false}]`

![](https://github.com/OfficineArduinoTorino/ITS-IoT-2019-2021/blob/master/img/toscano2.png)

