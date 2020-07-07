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

## Tracing `.eval`

```py
tr('add.eval(ctx)')
```
```
 --- modulename: metan, funcname: <module>
<string>(1):  --- modulename: metan, funcname: eval
```
The `.eval(self,ctx)` method goes to compute the given object in the computational [[context]]. Context holds variables bindings, also can run as a stack or message queue. `Object.eval` call results in [[Error]] exception, other node types override this method to do real computation. 
```
metan.py(118):         if len(self.nest) == 2:
metan.py(119):             lval = self.nest[0].eval(ctx)
 --- modulename: metan, funcname: eval
metan.py(92):     def eval(self, ctx): return self
metan.py(120):             rval = self.nest[1].eval(ctx)
 --- modulename: metan, funcname: eval
metan.py(92):     def eval(self, ctx): return self
metan.py(121):         if self.val == '+':
metan.py(122):             return lval.add(rval, ctx)
 --- modulename: metan, funcname: add
metan.py(109):         return Integer(self.val + that.val)
 --- modulename: metan, funcname: __init__
metan.py(106):         Primitive.__init__(self, int(V))
 --- modulename: metan, funcname: __init__
metan.py(17):         self.val = V
metan.py(18):         self.slot = {}
metan.py(19):         self.nest = []
>>> 
```