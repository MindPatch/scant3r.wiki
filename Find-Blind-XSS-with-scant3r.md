## Parameters
```
$ cat urls.txt | ./scant3r.py -m xss -b yourxssht.xss.ht
```

## Headers
first write the headers you wan't to scan in `modules/injheaders/headers.yaml`

```yaml
"User-agent": "Mozilla/5.0 (Macintosh; U; PPC Mac OS X; de-de) AppleWebKit/125.2 (KHTML, like Gecko) Safari/125.7"
"Refere": 'http://google.com'
```
run it
```
$ cat urls.txt | ./scant3r.py -m injheaders -b yourxssht.xss.ht
```

