for scanning the target from ssti


simple server for test
```python
from flask import Flask,request
from jinja2 import Environment

app = Flask(__name__)
Jinja2 = Environment()

@app.route('/')
def index():
   name = request.args.get('name','User , please add ?name=YOURNAME in the url')
   name = Jinja2.from_string('Hello ' + str(name) + '!').render()
   return name

app.run(port=3060)
```

simple command
```bash
$ echo "http://localhost:6030/?name=khaled" | ./scant3r.py -m ssti

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/

[!] Coded by: Khaled Nassar @knassar702
[!] Version: 0.8#Beta

[INFO][2021-08-07,21:59:03] scant3r -> Load ssti Module
[INFO][2021-08-07,21:59:03] scant3r -> Run modules.python.ssti
[INFO][2021-08-07,21:59:03] show_msg -> 
[+] SSTI: http://localhost:3060/
  Method: GET
  payload: scan{{2*5}}tr
  match: scan10tr
        ---- Request ----
        
GET http://localhost:3060/?name=hiscan%7B%7B2%2A5%7D%7Dtr HTTP/1.1
User-agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:86.0) Gecko/20100101 Firefox/86.0
Accept-Encoding: gzip, deflate
Accept: */*
Connection: keep-alive
Content-Type: text/html

        
        --------

```

wordlist: `wordlists/match/ssti.yaml`

```yaml
'scan{{2*5}}tr': 'scan10tr'
'scan<%= 2*5%>tr': 'scan10tr'
'scan${2*5}tr': 'scan10tr'
```