# Example
```
from reamber.quaver.QuaMapObj import QuaMapObj

q = QuaMapObj()
q.readFile("file.qua")
q.writeFile("fileOut.qua")
```

That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
qua = QuaMapObj()
qua.readFile("file.qua")
# qua.readFile("file2.qua") # Don't do this
# Do this
qua2 = QuaMapObj()
qua2.readFile("file2.qua")
```