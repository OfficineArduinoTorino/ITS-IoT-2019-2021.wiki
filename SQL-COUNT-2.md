**COUNT** <br>
È una funzione che restituisce il numero di elementi di un gruppo, come ad esempio ottenere il numero di tracce dalla tabella degli artisti, le playlist e così via.

**SINTASSI** <br>
COUNT([ALL | DISTINCT] expression);

**COUNT** <br>
Si comporta in base agli argomenti passati e all'opzione ALL o DISTINCT specificati.

_ALL:_ Conta tutti i valori non nulli inclusi i duplicati, viene utilizzata come funzione predefinita di **COUNT** <br>
_DISTINCT:_ Conta tutti i valori univoci e non nulli quando viene esplecitato. 

**ESEMPIO NODE-RED** <br>
![](https://raw.githubusercontent.com/OfficineArduinoTorino/ITS-IoT-2019-2021/master/img/template-db-ui.PNG)

**QUERY**: "SELECT albumid, COUNT (*) FROM tracks GROUP BY albumid HAVING COUNT(*) > 25 ORDER BY COUNT(*) DESC;"







