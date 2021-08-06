while doing bug bounty hunting, you need to automate your work by running your
recon tools from bash script but bash is not useful if you need many tasks like
subdomains-enum and get urls etc .., you need to wait for every domain to
finish his work, in scant3r you can run multi-tools on more than one domain for
make recon proess faster by run `exec` module 



### How can i add my tools ?
* add your tools in `modules/exec/conf.yaml`

for eaxmple

```yaml
subdomain enum:
    sublist3r: python3 ~/sublist3r/sublist3r.py -d 
    subfinder: subfinder -d 

geturls:
    waybackurls: waybackurls
    gau: gau

# Process Name:
#    TOOL NAME: command
```

### How can I pass my scant3r options to these tools .?
* basically add the option name in command line between {}

for example

```
subdomain enum:
    assetfinder: assetfinder -subs-only {domain}
    # eg : assetfinder -subs-only google.com
geturls:
    waybackurls: waybackurls {url} -t {timeout}
    # waybackurls https://nokia.com -t 10
```
#### how can i find scant3r options name ?
from `conf/opts.yaml` or run scant3r test module

```
$ echo 'http://php.net' | ./scant3r.py -m test

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/

[!] Coded by: Khaled Nassar @knassar702
[!] Version: 0.8#Beta

[INFO][2021-08-04,18:43:12] scant3r -> Load test Module
[INFO][2021-08-04,18:43:12] scant3r -> Run modules.python.test
{'urls': ['http://php.net'], 'headers': {}, 'cookies': {}, 'delay': 0, 'content_types': ['application/x-www-form-urlencoded', 'text/html'], 'methods': ['GET', 'POST'], 'modules': ['test'], 'one_scan': False, 'targetlist': False, 'genparam': False, 'proxy': {}, 'allow_redirects': False, 'blindxss': '', 'debug': False, 'host': '', 'random_agents': False, 'threads': 50, 'timeout': 10, 'url': 'http://php.net'}

```


#### Run it

```
$ cat domains.txt
vulnweb.com

$ cat domains.txt | ./scant3r.py -m exec

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/

[!] Coded by: Khaled Nassar @knassar702
[!] Version: 0.7#Beta

mx0.vulnweb.com
wpmulti1.vulnweb.com
www.wpmulti1.vulnweb.com
mx1.vulnweb.com
gd2.vulnweb.com
wsdtest2.vulnweb.com
gd3.vulnweb.com
testmetasploitable.vulnweb.com
http://testphp.vulnweb.com/showimage.php?file=8
http://testphp.vulnweb.com/showimage.php?file=8&size=160
http://testphp.vulnweb.com/showimage.php?file=vuln8&size=160
......
......

```




### How it works

1. load all tools from config file
2. open new thread for every domain

for example this my config file

```yaml
subenum:
    sublist3r: sublist3r -d {domin}

urls:
    gau: echo {url} | gau
```

in background
```yaml
New thread -> google.com
    COMMANDS :>
        RUN FIRST
            $ sublist3r -d google.com
        RUN Secound
            $ echo http://google.com | gau

New thread -> nokia.com
    COMMANDS :>
        RUN FIRST
            $ sublist3r -d nokia.com
        RUN Secound
            $ echo http://nokia.com | gau

RUN ALL THREADS
```
