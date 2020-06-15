```
from reamber.o2jam.O2JMapSetObj import O2JMapSetObj
o2j = O2JMapSetObj()
o2j.readFile("file.ojn")
```
That's it.

❗ OJM is not supported, hence the following will not be supported.
- Writing to O2Jam (OJN, OJM)
- Reading OJN
- Reading the Music File
- Exporting to MP3
- Exporting to Keysounds

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
o2j = O2JMapSetObj()
o2j.readFile("file.ojn")
# sm.readFile("file2.ojn") # Don't do this
# Do this
o2j2 = O2JMapSetObj()
o2j2.readFile("file2.ojn")
```