for sure scant3r works on modules written in python, but you run your tools/scripts with scant3r

for example this my golang script

```golang
package main

import (
    "fmt"
    "os"
)

func main() {

    argsWithProg := os.Args
    fmt.Println(argsWithProg)
}
```

* Create a folder for your script 

```
├── test_go
│   └── main.go

```

* write `run.yaml` file and add what the command of your module

```yaml
# SCPATH = modules/MODULE_NAME/
exec: echo {url} | go run ./$SCPATH/main.go
```
* run your script

```
$#  cat urls.txt | ./scant3r.py -m test_go
knassar702@OurPc ☭:$ echo 'http://google.com' | ./scant3r.py -m test_go.go
                          __ _____     
   ______________ _____  / /|__  /_____
  / ___/ ___/ __ `/ __ \/ __//_ </ ___/
 (__  ) /__/ /_/ / / / / /____/ / /    
/____/\___/\__,_/_/ /_/\__/____/_/ 

[!] Coded by: Khaled Nassar @knassar702
[!] Version: 0.7#Beta

[/tmp/go-build2240686566/b001/exe/main http://google.com]
```

also you can run bash/php/nodejs etc ...
by `core/settings/lang.yaml`


```yaml
php: php $MODULE {domain}
js: node $MODULE
go: echo {url} | go run $MODULE
sh: echo {url} | sh $MODULE

# extension : compiler run $MODULE -t {timeout} -d {domain}

```
put scant3r options name between {}
`$MODULE` = module name

