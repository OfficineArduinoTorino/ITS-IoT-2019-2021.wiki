Il comando **BETWEEN**.

Il flow prende 2 decimali in input e restituisce i campi della tabella "invoices" con il valore "total" incluso tra i due valori forniti in input.

Query: SELECT InvoiceId, BillingAddress, Total FROM invoices WHERE Total BETWEEN " + msg.payload.v1 + " and " + msg.payload.v2 + " ORDER BY Total

Il flow:

![](https://github.com/OfficineArduinoTorino/ITS-IoT-2019-2021/blob/master/img/Screenshot%20(9).png?raw=true)


`
[
    {
        "id": "e0a4d982.4baf68",
        "type": "tab",
        "label": "BETWEEN",
        "disabled": false,
        "info": ""
    },
    {
        "id": "a4b66851.027098",
        "type": "ui_button",
        "z": "e0a4d982.4baf68",
        "name": "",
        "group": "f025e791.407458",
        "order": 3,
        "width": 0,
        "height": 0,
        "passthru": false,
        "label": "Cerca",
        "tooltip": "",
        "color": "",
        "bgcolor": "",
        "icon": "",
        "payload": "",
        "payloadType": "str",
        "topic": "",
        "x": 310,
        "y": 380,
        "wires": [
            [
                "fcb37930.d2ef58"
            ]
        ]
    },
    {
        "id": "fcb37930.d2ef58",
        "type": "change",
        "z": "e0a4d982.4baf68",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "values",
                "tot": "flow"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 440,
        "y": 460,
        "wires": [
            [
                "cfb2ece3.1c4fa"
            ]
        ]
    },
    {
        "id": "3faf6799.9afd78",
        "type": "sqlite",
        "z": "e0a4d982.4baf68",
        "mydb": "240a2646.7cec3a",
        "sqlquery": "msg.topic",
        "sql": "",
        "name": "SQLite connection",
        "x": 710,
        "y": 460,
        "wires": [
            [
                "885f7275.3cfb6",
                "896a0cea.b30ff"
            ]
        ]
    },
    {
        "id": "885f7275.3cfb6",
        "type": "debug",
        "z": "e0a4d982.4baf68",
        "name": "",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "x": 810,
        "y": 540,
        "wires": []
    },
    {
        "id": "1c38ac99.9b1243",
        "type": "ui_numeric",
        "z": "e0a4d982.4baf68",
        "name": "",
        "label": "Valore Minore",
        "tooltip": "",
        "group": "f025e791.407458",
        "order": 1,
        "width": 0,
        "height": 0,
        "wrap": false,
        "passthru": true,
        "topic": "v1",
        "format": "{{value}}",
        "min": 0,
        "max": "100",
        "step": "0.1",
        "x": 420,
        "y": 100,
        "wires": [
            [
                "886a0c97.b6d8f"
            ]
        ]
    },
    {
        "id": "886a0c97.b6d8f",
        "type": "join",
        "z": "e0a4d982.4baf68",
        "name": "",
        "mode": "custom",
        "build": "object",
        "property": "payload",
        "propertyType": "msg",
        "key": "topic",
        "joiner": "\\n",
        "joinerType": "str",
        "accumulate": true,
        "timeout": "",
        "count": "1",
        "reduceRight": false,
        "reduceExp": "",
        "reduceInit": "",
        "reduceInitType": "",
        "reduceFixup": "",
        "x": 600,
        "y": 140,
        "wires": [
            [
                "83536783.655398",
                "fb24a789.3927a8"
            ]
        ]
    },
    {
        "id": "83536783.655398",
        "type": "change",
        "z": "e0a4d982.4baf68",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "values",
                "pt": "flow",
                "to": "payload",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 780,
        "y": 80,
        "wires": [
            []
        ]
    },
    {
        "id": "591c3ac3.188d74",
        "type": "ui_numeric",
        "z": "e0a4d982.4baf68",
        "name": "",
        "label": "Valore Maggiore",
        "tooltip": "",
        "group": "f025e791.407458",
        "order": 2,
        "width": 0,
        "height": 0,
        "wrap": false,
        "passthru": true,
        "topic": "v2",
        "format": "{{value}}",
        "min": 0,
        "max": "100",
        "step": "0.1",
        "x": 420,
        "y": 160,
        "wires": [
            [
                "886a0c97.b6d8f"
            ]
        ]
    },
    {
        "id": "fb24a789.3927a8",
        "type": "debug",
        "z": "e0a4d982.4baf68",
        "name": "",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "false",
        "x": 830,
        "y": 180,
        "wires": []
    },
    {
        "id": "896a0cea.b30ff",
        "type": "ui_template",
        "z": "e0a4d982.4baf68",
        "group": "9e81b377.e6e71",
        "name": "UI table",
        "order": 1,
        "width": "6",
        "height": 15,
        "format": "<style>\n.table\n{\n    background:#242424;\n    color:#db0d22;\n}\n</style>\n<div class=\"table\">\n<table style=\"width:100%\">\n  <tr>\n    <th>InvoiceId</th>\n    <th>BillingAddress</th>\n    <th>Total</th>\n  </tr>\n  <tr ng-repeat=\"x in msg.payload | limitTo:50\">\n    <td>{{msg.payload[$index].InvoiceId}}</td>\n    <td>{{msg.payload[$index].BillingAddress}}</td>\n    <td>{{msg.payload[$index].Total}}</td>\n  </tr>\n</table>\n</div>",
        "storeOutMessages": true,
        "fwdInMessages": true,
        "templateScope": "local",
        "x": 880,
        "y": 380,
        "wires": [
            []
        ]
    },
    {
        "id": "cfb2ece3.1c4fa",
        "type": "function",
        "z": "e0a4d982.4baf68",
        "name": "Query",
        "func": "query = \"SELECT InvoiceId, BillingAddress, Total FROM invoices WHERE Total BETWEEN \" + msg.payload.v1 + \" and \" + msg.payload.v2 + \" ORDER BY Total;\";\n\nmsg.topic = query;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 570,
        "y": 380,
        "wires": [
            [
                "3faf6799.9afd78"
            ]
        ]
    },
    {
        "id": "7a76bd18.c5ea94",
        "type": "comment",
        "z": "e0a4d982.4baf68",
        "name": "suggest values 13/20",
        "info": "",
        "x": 200,
        "y": 140,
        "wires": []
    },
    {
        "id": "f025e791.407458",
        "type": "ui_group",
        "z": "",
        "name": "Scegli range di ricerca",
        "tab": "8aaaca10.8a9418",
        "order": 1,
        "disp": true,
        "width": "6",
        "collapse": false
    },
    {
        "id": "240a2646.7cec3a",
        "type": "sqlitedb",
        "z": "",
        "db": "C:\\sqlite3\\db\\chinook.db",
        "mode": "RWC"
    },
    {
        "id": "9e81b377.e6e71",
        "type": "ui_group",
        "z": "",
        "name": "Cerca",
        "tab": "8aaaca10.8a9418",
        "order": 2,
        "disp": false,
        "width": "6",
        "collapse": false
    },
    {
        "id": "8aaaca10.8a9418",
        "type": "ui_tab",
        "z": "",
        "name": "BETWEEN",
        "icon": "dashboard",
        "order": 10,
        "disabled": false,
        "hidden": false
    }
]`