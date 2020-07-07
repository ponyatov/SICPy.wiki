# `.eval()` computation in [[context]]

```py
add = Op('+') // Integer(137) // Integer(349)
print(add)
```
```
<op:+> @7f5b203dc710
        0: <integer:137> @7f5b203dc748
        1: <integer:349> @7f5b203dc780
```
```py
ctx = Object('context')
print(add.eval(ctx))
```
```
<integer:486> @7f213eeca9b0
```
`metaL` follows functional languages paradigm: computation of a value does not affect on its source expression:
```py
print(add)
```
```
<op:+> @7f5b203dc710
        0: <integer:137> @7f5b203dc748
        1: <integer:349> @7f5b203dc780
```
