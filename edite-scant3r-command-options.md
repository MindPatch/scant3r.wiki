hello , scant3r loads all options from `core/settings/opts.yaml` file
so add your options to opts.yaml file , like that

```yaml
myoption:
    - option: '-j'
    - type: 'string' # int > integer | false > this option doesn't require data
    - action: 'store' # store > store data | store_true > if the option in command line | option value = True
    - help: "add custom option" # about option
    - default: '{}' # default value of option argument
# all options in class so to store your option in opts ,write what you want do with the argument
    - exec: 'self.myoption = opts.myoption'
```

### add AUTH Option

```yaml
auth:
  - option: '-o'
  - type: string
  - action: 'store'
  - help: add auth header
  - default: ''
  - exec: 'self.auth = extractHeaders(self.auth)'
```

```$ ./scant3r.py -h 

Options:
  -h | show help menu and exit
  -o | add auth header
   ... | ...

```

run it 
```$ ./scant3r.py -o 'man: LOL' -m test

   ____              __  ____
  / __/______ ____  / /_|_  /____
 _\ \/ __/ _ `/ _ \/ __//_ </ __/
/___/\__/\_,_/_//_/\__/____/_/


[!] Coded by : Khaled Nassar @knassar702
[!] Version : 0.7#Beta
    	
Modules Loaded :> 1
Hello , for testing 

Your Options:  {'urls': ['http://google.com'],'auth': {'man': 'LOL'},.....]
```