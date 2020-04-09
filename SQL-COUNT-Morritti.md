**COUNT** <br>
È una funzione che restituisce il numero di elementi di un gruppo, come ad esempio ottenere il numero di tracce dalla tabella degli artisti, le playlist e così via.

**SINTASSI** <br>
COUNT([ALL | DISTINCT] expression);

**COUNT** <br>
Si comporta in base agli argomenti passati e all'opzione ALL o DISTINCT specificati.

_ALL:_ Conta tutti i valori non nulli inclusi i duplicati, viene utilizzata come funzione predefinita di **COUNT** <br>
_DISTINCT:_ Conta tutti i valori univoci e non nulli quando viene esplecitato. 

**ESEMPIO NODE-RED** <br>
![](https://raw.githubusercontent.com/OfficineArduinoTorino/ITS-IoT-2019-2021/master/img/morritti.PNG)

**QUERY**: "SELECT albumid, COUNT (*) FROM tracks GROUP BY albumid HAVING COUNT(*) > 25 ORDER BY COUNT(*) DESC;"

**JSON**<br>
`[{"id":"f0a8ce8b.5f84f","type":"tab","label":"sq.count.2","disabled":false,"info":""},{"id":"a4ca6a8f.8483a8","type":"inject","z":"f0a8ce8b.5f84f","name":"COUNT2","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":120,"wires":[["79c16ece.f21b"]]},{"id":"194d084b.ff13c8","type":"sqlite","z":"f0a8ce8b.5f84f","mydb":"f5da2f5c.3ef4f","sqlquery":"msg.topic","sql":"","name":"Chinook","x":440,"y":240,"wires":[["c9abc627.768ab8"]]},{"id":"c9abc627.768ab8","type":"debug","z":"f0a8ce8b.5f84f","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":670,"y":280,"wires":[]},{"id":"79c16ece.f21b","type":"function","z":"f0a8ce8b.5f84f","name":"COUNT2","func":"msg.topic = \"SELECT albumid, COUNT (*) FROM tracks GROUP BY albumid HAVING COUNT(*) > 25 ORDER BY COUNT(*) DESC;\"\nreturn msg;","outputs":1,"noerr":0,"x":260,"y":200,"wires":[["194d084b.ff13c8"]]},{"id":"f5da2f5c.3ef4f","type":"sqlitedb","z":"","db":"C:\\Users\\MMorr\\Desktop\\iot\\chinook.db","mode":"RWC"}]`






