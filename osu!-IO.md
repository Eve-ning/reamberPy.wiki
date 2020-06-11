# Example
```
from reamber.osu.OsuMapObj import OsuMapObj

osu = OsuMapObj()
osu.readFile("file.osu")
osu.writeFile("fileOut.osu")
```

That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
osu = OsuMapObj()
osu.readFile("file.osu")
# osu.readFile("file2.osu") # Don't do this
# Do this
osu2 = OsuMapObj()
osu2.readFile("file2.osu")
```