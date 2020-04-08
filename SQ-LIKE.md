L'operatore **LIKE** viene utilizzato nella clausola **WHERE** per cercare uno specifico "pattern" in una colonna,
ad esempio : <br>
 _"WHERE Name LIKE '%Luca%' "_ troverà tutte le righe contenenti "Luca" in qualsiasi posizione.

Esistono due caratteri speciali utilizzati insieme all'operatore Like:
* % - Il segno di percentuale rappresenta zero, uno o più caratteri
* _ - Il segno underscore rappresenta un singolo carattere

La Query utiliazzata in questo flow è la seguente: <br>
`  SELECT trackid,name FROM tracks WHERE name LIKE '%name%'   `

***
![](https://github.com/OfficineArduinoTorino/ITS-IoT-2019-2021/blob/master/img/SQ-Like.PNG)

***
Ad esempio cercando la parola "wild" otteniamo il segente risultato: <br>
![](https://github.com/OfficineArduinoTorino/ITS-IoT-2019-2021/blob/master/img/SQ-Like2.PNG)

***
Codice Flow:<br>
<code>[
   {
      "id":"af955dad.5063d",
      "type":"tab",
      "label":"SQL-LIKE",
      "disabled":false,
      "info":""
   },
   {
      "id":"e3f6341a.267288",
      "type":"comment",
      "z":"af955dad.5063d",
      "name":"https://www.sqlitetutorial.net/sqlite-like/",
      "info":"",
      "x":970,
      "y":260,
      "wires":[

      ]
   },
   {
      "id":"d4914331.ee9a",
      "type":"sqlite",
      "z":"af955dad.5063d",
      "mydb":"a9deacea.e3aee",
      "sqlquery":"msg.topic",
      "sql":"",
      "name":"SQLite Tutorial Database",
      "x":1010,
      "y":300,
      "wires":[
         [
            "ed12df2c.1db79"
         ]
      ]
   },
   {
      "id":"ed12df2c.1db79",
      "type":"ui_template",
      "z":"af955dad.5063d",
      "group":"cbf1a4c6.6214c8",
      "name":"trackid, name",
      "order":1,
      "width":"6",
      "height":"16",
      "format":"<style>\n.table\n{\n   \n    background:#009999;\n}\n</style>\n<div class=\"table\">\n<table style=\"width:100%\">\n  <tr>\n    <th>TrackId</th> \n    <th>Name</th>\n  </tr>\n  <tr ng-repeat=\"x in msg.payload | limitTo:50\">\n    <td>{{msg.payload[$index].TrackId}}</td>\n    <td>{{msg.payload[$index].Name}}</td>\n  </tr>\n</table>\n</div>",
      "storeOutMessages":true,
      "fwdInMessages":true,
      "templateScope":"local",
      "x":1240,
      "y":300,
      "wires":[
         [

         ]
      ]
   },
   {
      "id":"5cdad76.7cf5028",
      "type":"function",
      "z":"af955dad.5063d",
      "name":"SELECT trackid,name FROM track WHERE name LIKE '%msg%'",
      "func":"var name = msg.payload;\nname.toString();\n\nmsg.topic = \"SELECT trackid,name FROM tracks WHERE name LIKE \"+ name;\nreturn msg;\n\n\n",
      "outputs":1,
      "noerr":0,
      "x":620,
      "y":340,
      "wires":[
         [
            "316a3a0b.e70d06",
            "d4914331.ee9a",
            "ed12df2c.1db79"
         ]
      ]
   },
   {
      "id":"316a3a0b.e70d06",
      "type":"debug",
      "z":"af955dad.5063d",
      "name":"",
      "active":false,
      "tosidebar":true,
      "console":false,
      "tostatus":false,
      "complete":"payload",
      "targetType":"msg",
      "x":850,
      "y":440,
      "wires":[

      ]
   },
   {
      "id":"384dcf6.5f86b3",
      "type":"ui_text_input",
      "z":"af955dad.5063d",
      "name":"",
      "label":"",
      "tooltip":"",
      "group":"eea06b49.756f98",
      "order":1,
      "width":0,
      "height":0,
      "passthru":true,
      "mode":"text",
      "delay":300,
      "topic":"name",
      "x":120,
      "y":420,
      "wires":[
         [
            "41a445b7.89d6bc"
         ]
      ]
   },
   {
      "id":"d0423df.74555c",
      "type":"debug",
      "z":"af955dad.5063d",
      "name":"",
      "active":false,
      "tosidebar":true,
      "console":false,
      "tostatus":false,
      "complete":"true",
      "targetType":"full",
      "x":410,
      "y":440,
      "wires":[

      ]
   },
   {
      "id":"41a445b7.89d6bc",
      "type":"function",
      "z":"af955dad.5063d",
      "name":"add % to payload",
      "func":"var name =\"'%\"+msg.payload+\"%'\";\nmsg.payload=name;\nreturn msg;",
      "outputs":1,
      "noerr":0,
      "x":230,
      "y":340,
      "wires":[
         [
            "5cdad76.7cf5028",
            "d0423df.74555c"
         ]
      ]
   },
   {
      "id":"a9deacea.e3aee",
      "type":"sqlitedb",
      "z":"",
      "db":"C:\\Users\\GGian\\Desktop\\IoT\\chinook.db",
      "mode":"RWC"
   },
   {
      "id":"cbf1a4c6.6214c8",
      "type":"ui_group",
      "z":"",
      "name":"Result",
      "tab":"531c4b.052f83b4",
      "order":2,
      "disp":true,
      "width":"6",
      "collapse":false
   },
   {
      "id":"eea06b49.756f98",
      "type":"ui_group",
      "z":"",
      "name":"Search Track",
      "tab":"531c4b.052f83b4",
      "order":1,
      "disp":true,
      "width":"6",
      "collapse":false
   },
   {
      "id":"531c4b.052f83b4",
      "type":"ui_tab",
      "z":"",
      "name":"SQL-LIKE",
      "icon":"dashboard",
      "disabled":false,
      "hidden":false
   }
]<\code>