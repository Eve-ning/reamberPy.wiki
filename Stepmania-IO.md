```
from reamber.sm.SMMapSetObj import SMMapSetObj
sm = SMMapSetObj()
sm.readFile("file.sm")
sm.writeFile("fileOut.sm")
```
That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
sm = SMMapSetObj()
sm.readFile("file.sm")
# sm.readFile("file2.sm") # Don't do this
# Do this
sm2 = SMMapSetObj()
sm2.readFile("file2.sm")
```