L'operatore **LIKE** viene utilizzato nella clausola **WHERE** per cercare uno specifico "pattern" in una colonna,
ad esempio : <br>
 _"WHERE Name LIKE '%Luca%' "_ troverà tutte le righe contenenti "Luca" in qualsiasi posizione.

Esistono due caratteri speciali utilizzati insieme all'operatore Like:
* % - Il segno di percentuale rappresenta zero, uno o più caratteri
* _ - Il segno underscore rappresenta un singolo carattere

La Query utiliazzata in questo flow è la seguente: <br>
`  SELECT trackid,name FROM tracks WHERE name LIKE '%name%'   `

***
