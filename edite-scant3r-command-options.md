
you shloud to know scant3r loads all options from `conf/opts.yaml` file , but how ?


```
option_name:
    - option:
        "-z" # short option arg
        "--say-hello" # long option arg
    - type: int # type of input
    - help: "What this option do"
    - default: 50 # default value if this option never called
    - save_content: true # get the content of the args
    - exec: 'dict_args["option_name"] = value' # value = the value of option
```


### Why ?
if your module need more options , for example auth option 

```yaml
auth:
  - option: 
        - '-a'
        - '--auth-option'
  - type: string
  - save_content: true
  - help: Add auth header
  - default: ''
  - exec: 'dict_args["auth_header"] = value + " |  AUTH OPTION TEST XD"'
```


```
$ ./scant3r.py -h 

Options:
  -a, --auth-option | add auth header
   ... | ...

```

```

$ echo http://google.com | ./scant3r.py -o 'man: LOL' -m test

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/


[!] Coded by : Khaled Nassar @knassar702
[!] Version : 0.7#Beta
    	
Your Options:  {'urls': ['http://google.com'],'auth': "man: LOL | AUTH OPTION TEST XD",.....]
```

congrats you add new option for your module but you need to put the input in function 
if you have new option you can add it in `core/libs/all/data.py` and import it in `core/libs/all/args.py` 

for example 

```python
# core/libs/all/data.py
def auth_header(txt: string) -> dict:
    header_name = txt.split(':')[0]
    header_value = txt.split(':')[1]
    return {header_name:header_value} 
```

```python
# core/libs/all/args.py

from .data import auth_header
```

```yaml
auth:
  - option: 
        - '-a'
        - '--auth-option'
  - type: string
  - save_content: true
  - help: Add auth header
  - default: ''
  - exec: 'dict_args["auth_header"] = auth_header(value)'
```





```

$ echo http://google.com | ./scant3r.py -o 'man: LOL' -m test

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/


[!] Coded by : Khaled Nassar @knassar702
[!] Version : 0.7#Beta
    	
Your Options:  {'urls': ['http://google.com'],'auth': {"man": "LOL"},.....]
```
