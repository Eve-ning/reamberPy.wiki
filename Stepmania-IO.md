```
from reamber.sm.SMMapSetObject import SMMapSetObject
sm = SMMapSetObject()
sm.readFile("file.sm")
sm.writeFile("fileOut.sm")
```
That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
sm = SMMapSetObject()
sm.readFile("file.sm")
# sm.readFile("file2.sm") # Don't do this
# Do this
sm2 = SMMapSetObject()
sm2.readFile("file2.sm")
```