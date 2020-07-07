# `Object`

```py
class Object:
    def __init__(self, V):
        self.val = V
        self.slot = {}
        self.nest = []
    def _type(self): return self.__class__.__name__.lower()
    def _val(self): return '%s' % self.val
```
