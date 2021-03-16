hello , scant3r loads all options from `core/settings/opts.yaml` file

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
  - help: add auth header
  - default: ''
  - exec: self.auth = extractHeaders(self.auth)
```