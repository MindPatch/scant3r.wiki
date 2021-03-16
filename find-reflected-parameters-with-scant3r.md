```bash
$ echo http://google.com/search?q= |./scant3r.py -m reflect -n
# you can add more methods 
# ./scant3r.py -m reflect -n -y GET,POST,PUT

[Refelct] Found :> {'http://google.com/search?q=scanHBDtr': 'GET'}

```