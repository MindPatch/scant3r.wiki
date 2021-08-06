
* Normal
first scant3r witing for the urls you can pass them to scant3r with `pipe` or `text file` 

```bash
$ echo "http://google.com/search?q=" | ./scant3r.py
$ ./scant3r.py -l targets.txt
```
here scant3r will start scanning with this modules in scanning map (`conf/main_scan.yaml`)
```
- xss
- xss_param
- sqli
- rce
- injheaders
- cve
- firebase
- paths
- secrets
- ssrf
- ssti 
```
you can remove and add more modules as you want


if you need to ignore scanning map and choes the modules you want to run you can use `-m` option and add the module name

```bash
# module name is just an example

$ echo yourtarget.com | ./scant3r.py -m module
```
for run more modules in same time
```bash
$ echo "http://google.com/?q=" | ./scant3r.py -m module,module2,module3
```

you module run but you need to avoid the ip block you can run `-R` option for generate random-user-agents or `-s` for stop sending requests after one request

```bash
$ echo "http://google.com" | ./scant3r.py -m module,module2,module3 -R
$ echo "http://google.com" | ./scant3r.py -m module,module2,module3 -R -s 4 # sleep 4 secounds after send the request
```

you target has endpoint recive json content type ?
you can make scant3r convert the request to json by `-c` option

```bash
$ echo 'http://test.com/?test=1' | ./scant3r.py -m module -c json
```
your endpoint support both content-types ?
```
$ echo 'http://test.com/?test=1' | ./scant3r.py -m module -c json,plane
```

need to add custom http headers for example `Auth: your TOKEN`
 
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query" | python3 scant3r.py -H "Auth: U2NhblQzcgo="
```

need more http headers ?
just add `\n` after header value
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query" | python3 scant3r.py -H "Auth: U2NhblQzcgo=\nNew Header: NEW VALUE" 
```

need more http methods ?
for normal usage scant3r use `POST` and `GET` methods if you need more just use `-y` option

```bash
# send requests with GET and POST and PUT methods
$ echo 'http://python.org' | ./scant3r.py -y GET,POST,PUT -m xss,injheaders
```

need to set custom timeout value for all requests
scant3r timeout value is `10`
```bash
$ echo "http://testphp.vulnweb.com/search.php" | python3 scant3r.py -t 1000
```
need to set custom threads just use `-w` option

* set threads range
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query&searchFor=1&goButton=go" | python3 scant3r.py -w 50
```
* set http proxy
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query&searchFor=1&goButton=go" | python3 scant3r.py -p http://localhost:8080
```
* follow 302 redirects
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query&searchFor=1&goButton=go" | python3 scant3r.py -r
```
* dump http requests/responses
```bash
$ echo "http://testphp.vulnweb.com/search.php?test=query&searchFor=1&goButton=go" | python3 scant3r.py -H "Auth: U2NhblQzcgo=" -d
```
