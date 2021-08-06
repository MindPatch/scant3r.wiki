scant3r xss modules



`xss`: for put xss payload in parameter value (eg: `?test=1<PAYLOAD>`)
`xss_param`: for inject xss payload in paramter name (eg: `?test<PAYLOAD>=1`)
also you can add you xsshunter host into scant3r with `-b` option

normal xss wordlists: `wordlists/txt/xss.txt` <br>
blind xss wordlists: `wordlists/txt/bxss.txt`


for scan your target with (blind) xss in paramter name and value you can use the both modules
```
$ ./scant3r.py -m xss,xss_param -b (username).xss.ht
```
