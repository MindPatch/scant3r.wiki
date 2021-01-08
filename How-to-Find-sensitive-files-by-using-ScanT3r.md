
## Steps:
* open `scant3r/modules/active/paths.py`
* add your file and match

```python
"""
paths = {
  "/PATH":"MESSAGE",
  "/PATH2":200 # status code
    }
"""


paths = {
    '/phpinfo.php':'PHP Version',
    '/PI.php':'PHP Version',
    '/+CSCOT+/translation-table?type=mst&textdomain=/%2bCSCOE%2b/portal_inc.lua&default-language&lang=../':'dofile("',
    '/pluto/portal':'<title>Pluto Portal</title>',
    '/upload.php':'upload',
    '/admin.php.bak':200
        }
```

```bash
$ cat subdomains.txt | python3 scant3r.py -m paths -w 100 -R

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/


[!] Coded by : Khaled Nassar @knassar702
[!] Version : 0.6#Beta
    	
[!] timeout : 10
[!] random-agent : False
[!] threads : 100
[!] module : paths,
[!] URLS : 715
[!] host : None

[+] Found :> http://████████/admin.bak
```