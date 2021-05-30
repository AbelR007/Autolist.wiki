# Looped Loops
**Module** : `autolist.autocorrect_list(str, list)`

Looped loops is an go-to module whenever you want autocorrection. It automatically corrects the word and always provide a resulting value, making it viable even due to less accuracy.

## Examples

- Basic example where string and list is given
```py
import autolist as al

mystring = "strong"
mylist = ["string","list"]
al.autocorrect_list(mystring, mylist)
```
- Popular example where list is given but string is accepted from user
```py
import autolist as al

mystring = input ("Enter string :")
mylist = ["string","list"]
al.autocorrect_list(mystring, mylist)
```