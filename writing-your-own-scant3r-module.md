when writing your own python script, you need to learn adjust threading and option parser and fix connection errors etc..
in scant3r all you have to do is write **main** function and scant3r will organize all issues (threades,errors,etc..) you will find some functions will help you to write a greate module :D

***

### Steps:
* write main funcation with opts argument :D
```python
def main(opts):
   print(opts)
```
and save it in `modules/active/yourmodulename.py`

>> 
what is opts argument .?
* opts = all scant3r options


```python
$ echo http://127.0.0.1:5000/ | ./scant3r.py -R -m example -w 100

{'proxy': None,
   'cookie': None,
   'timeout': 10,
   'Headers': {},
   'list': None,
   'random-agent': True,
   'threads': 100,
   'module': ['example'],
   'url': 'http://127.0.0.1:5000/',
   'host': None}
```
to fetch option just add `opts['OPTION']` for example `opts['url']`

* run your module
`$ echo 'http://google.com/' | python3 scant3r.py -m youmodulename`

## all functions

| function              | Description                   |
| :-------------    | :-------------                |
| NewRequest | http request module with all user options (cookies/headers/etc..)|
| post_data | add string value to dictionary (for cookies,post/put parameters)|
| urlencoder | url encoding|
| ShowMessage | print output of scanner/modules|
| extractHeaders | add headers value to dictionary|
| insertAfter | Insert some string into given string at given index 





#### post_data
```python
>> from libs import post_data
>> post_data('id=1&user=admin')

{
  'id':'1',
  'user':'admin'
}
```

#### NewRequest
```python
>> from libs import NewRequest as nq
>> from libs import post_data

# nq.Dump() -> dump connection setup (headers,cookies,etc..)
# nq.Update() -> Update connection setup
# -> read NewRequest Class for more info https://github.com/knassar702/scant3r/blob/master/libs/requester.py
# nq.Get(URL) -> GET method
#-------------
# nq.Post(URL,PARAMETERS) -> POST Method
# nq.Put(URL,PARAMETERS) -> PUT Method

>> nq.Get('http://testphp.vulnweb.com/search.php?test=query')
>> nq.Post('http://testphp.vulnweb.com/search.php',{'test':'query'})
>> nq.Put('http://testphp.vulnweb.com/search.php',{'test':'query'})

## you can use post_data function with Post and Put Methods

>> nq.Post('http://testphp.vulnweb.com/search.php',post_data('test=query'))
>> nq.Put('http://testphp.vulnweb.com/search.php',post_data('test=query'))

## add request body without regulation

>> nq.Post('http://testphp.vulnweb.com/search.php','\t\n\t\nX:\n\tGET / HTTP/1.1\nHost: php.net\nUser-agent: fff\n')
>> nq.Put('http://testphp.vulnweb.com/search.php','\t\n\t\nX:\n\tGET / HTTP/1.1\nHost: php.net\nUser-agent: fff\n')
```
##### extractHeaders
```python
>> from libs import extractHeaders
>> headers = '''
Auth: c2NhbnQzcgo=
Host: knassar702.github.io
'''
>> extractHeaders('Auth: c2NhbnQzcgo=')
{'Auth': 'c2NhbnQzcgo=',"Host":"knassar702.github.io"}
```
##### urlencoder
```python
>> from libs import urlencoder
>> urlencoder('<',1)
%3c
%3c <
>> urlencoder('<',2)
%25%33%63
# %25%33%63 > %3c > <
```
#### insertAfter
```python
>> from libs import insertAfter
insertAfter('TEXT','INSERT_AFTER','NewText')

>> insertAfter('http://site.com/?msg=hi','=','<svg/onload=alert(1)>')
http://site.com/?msg=<svg/onload=alert(1)>
```
#### ShowMessage
```python
>> from core import ShowMessage as show
>> show.bug(bug='Cross-site scripting',payload='<img src=x onerror=alert(1)>',method='GET',parameter='q',target='http://mysite.com',link='q=<img src=x onerror=alert(1)>')
```

#### Colors
```python
>> from core import green,good
>> print(f'{good} Yes')
[+] Yes
```
You can find all colors in `core/colors.py` file

### Examples :

*  open urls

```python
from libs import NewRequest as nq


def run(opts):
  for url in opts['url']:
      r = nq.Get(url)
      # 0 == error
      if r != 0:
        print(f'[+] Done :> {url}')
      
```
* open urls with single function

```python
from libs import NeqRewuest as nq

def openlink(url):
  r = nq.Get(url)
  if r != 0:
    print(f'[+] Done :> {url}')

def main(opts):
    openlink(opts['url'])
```
save it in `scant3r/modules/myscript.py`
run 
```
$ echo 'http://google.com'|python3 scant3r.py -m myscript
```

#### scan website from cve-2019-20141
```python
#!/usr/bin/env python3

from libs import NewRequest as nq
from libs import post_data
from core import ShowMessage as show
from core import info,bad
from urllib.parse import urlparse,urljoin


def add_path(url):
    paths = [
            "data/sample-register-form.php",
            "data/sample-login-form.php",
            "data/autosuggest-remote.php",
            "data/sample-forgotpassword-form.php",
            "data/login-form.php"
            ]
    urls = []
    for path in paths:
        urls.append(urljoin(url,path))
    return urls

def main(opts):
    NEON_CVE(opts['url'])
def NEON_CVE(url):
    urls = add_path(url)
    for u in urls:
        r = nq.Post(u,post_data('q=<img src=x onerror=alert(1)>'))
        if '<img src=x onerror=alert(1)>'.encode('utf-8') in r.content:
            show.bug(bug='Cross-site scripting',payload='<img src=x onerror=alert(1)>',method='GET',parameter='q',target=u,link='q=<img src=x onerror=alert(1)>')
  
```

* Custom Payloads
```python3
from libs import NewRequest as nq
from core import good,bad
# payload: match
payloads = {
   'for{{2*2}}test':'for4test',
   'phpinfo()':'PHP Version'
}
def inject(host):
    try:
         for payload,match in payloads.items():
            for parameter in host.split('?')[1].split('&'):
               new_host = host.replace(parameter,parameter+payload)
               r = nq.Get(new_host)
               if r != 0:
                  if re.findall(match,r.content.decode()):
                      print(f'{good} Found :> {payload}|{match}')
     except Exception as e:
         print(f'{bad} e')



def main(opts):
    inject(opts['url'])

```

Thanks