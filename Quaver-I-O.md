# Example
```
from reamber.quaver.QuaMapObject import QuaMapObject

q = QuaMapObject()
q.readFile("file.qua")
q.writeFile("fileOut.qua")
```

That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
qua = QuaMapObject()
qua.readFile("file.qua")
# qua.readFile("file2.qua") # Don't do this
# Do this
qua2 = QuaMapObject()
qua2.readFile("file2.qua")
```