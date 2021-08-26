in your pentesting process you need to guess for http parameter with multi
methods and content-types ,  you can use some awesome tools like
[ParamPamPam](https://github.com/Bo0oM/ParamPamPam) or
[Arjun](https://github.com/s0md3v/Arjun) but in scant3r we've build another
module for do something like these tools but for find Blind SSRF parameters that dosent change response body/header
for example 
```python
# pip install flask requests

from flask import Flask,request
import requests

app = Flask(__name__)

# the path of endpoint
@app.route('/')
def index():
    # check for url parameter
    if request.args.get('url',None):
        # if url parameter in url try to send a http request
        url = request.args.get('url')
        try:
            # send a http request
            requests.get(url)
        except:
            # if the request field send a report for corp log
            requests.get('http://corpsiteofcompany.log/downsite?url=' + url)
    # the response
    return "Hello Wolrd :D"

if __name__ == '__main__':
    app.run() # run the server
```

if you tried something like ParamPamPam or arjun it will not find this parameter but with scant3r you can add you host (like burpcall) and run it and scant3r will start add your host with parameter name to url parameters and request body and scan the parameters with another modules like (xss,ssrf,ssti etc..) for find more bugs :D

you can start with this command 
```
$ echo "http://testphp.vulnweb.com/showimage.php" | ./scant3r.py -m lorsrf --host http://youtburpcall.org
```
or if you need json request
```
$ echo "http://testphp.vulnweb.com/showimage.php" | ./scant3r.py -m lorsrf --host http://youtburpcall.org -c json
```
or use both content-types
```
$ echo "http://testphp.vulnweb.com/showimage.php" | ./scant3r.py -m lorsrf --host http://youtburpcall.org -c json,plane
```
need more http methods ?
```
$ echo "http://testphp.vulnweb.com/showimage.php" | ./scant3r.py -m lorsrf --host http://youtburpcall.org -c json,plane --method POST,GET,PUT,DELETE
```
you can use `-R` option for generate random user agents
```
$ echo "http://testphp.vulnweb.com/showimage.php" | ./scant3r.py -m lorsrf --host http://youtburpcall.org -c json,plane --method POST,GET,PUT,DELETE -R
```

### Demo

https://user-images.githubusercontent.com/45688522/128533776-fdbb0ba1-aab7-46ae-8b9d-126ce3433508.mp4

### Wordlists

you can find parameters wordlist in `wordlists/txt/ssrf_parameters.txt`


### Tips
if you dont have a OOB host you can use [OAST](https://www.zaproxy.org/blog/2021-08-23-oast-with-owasp-zap/) Add-on in [zaproxy](https://zaproxy.com)