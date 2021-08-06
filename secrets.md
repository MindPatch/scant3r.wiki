

while doing bug bounty hunting you need to check for JS files for find secrets varibales (API keys, ssh keys, etc ..) 

**why ?**

because the developers sometimes forget to remove this api keys from there code after deploy the app for exampe (JWT for admin account , ETC .. )


we've build a simple module called `secrets` for scan all urls for this attacks by simple regex list you can add/remove as you want


```bash
$ cat urls.txt | ./scant3r.py -m secrets

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/

[!] Coded by: Khaled Nassar @knassar702
[!] Version: 0.8#Beta

[+] SECRET: http://127.0.0.1:5000/test
  Method: GET
  Found: json_web_token
  Match: ['eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c']
---- Request ----

GET http://127.0.0.1:5000/test HTTP/1.1
User-agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:86.0) Gecko/20100101 Firefox/86.0
Accept-Encoding: gzip, deflate
Accept: */*
Connection: keep-alive

```



#### Examples

```
# https://github.com/tomnomnom/waybackurls
# https://github.com/lc/subjs

$ waybackurls nokia.com | subjs | ./scant3r.py -m secrest
```


### How it works ? 

1. send a simple http request by GET method 
2. try to find double/single qoutes from http response (eg: var name="Khaled")
3. matching with regex list and http response
4. display the matches cases


**WEBSITE Siad:** 

```
<script>
const this_me = "Привет"
</script>
```

**secrets Siad:** Hello i've found this `"Привет"`, I will match with my regex list

**secrets Siad:** Hmmm i cant find any match , ! ignore !

**NEW WEBSITE:**
```
<script>
const key = "810248214218491284091841209"
<script>
```
**secrets Said:** i've found this `81024821421849128409184120` , I will match with my regex list

**secrets Said:** YEAH i've found this match with JWT KEY :D





### Module like this ?
`cve` module has something like secrest but with YAML Template

