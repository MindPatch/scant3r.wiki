
for sure scant3r works on modules written in python, but you can run your tools/scripts with scant3r options

for example i want to send http request from curl with scant3r options

we'll learn how to add this inside scant3r



### Steps

* Create new folder for your script in this path `modules/scripts/SCRIPT_NAME` 

* Write `run.yaml` file and add what the command of your module

```yaml
# SCPATH = modules/MODULE_NAME/

# options name from opts.yaml inside {}
# echo {url} {timeout} etc ....

exec: curl {url} -sk --timeout {timeout}

# Remove some text from output like logo of your tool
remove:
  word: <script>.*.
  regex: true

# if this word in the output thats the script find thing
# note this value passed in regex !
match: hackerman

```

```
├── curl_test
|   └── run.yaml 
```

