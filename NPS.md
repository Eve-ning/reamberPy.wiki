# Example
```
from reamber.osu.OsuMapObj import OsuMapObj
from reamber.quaver.QuaMapObj import QuaMapObj
from reamber.sm.SMMapSetObj import SMMapSetObj
from reamber.algorithms.analysis.note.nps import npsPlot
import matplotlib.pyplot as plt

def osu(self):
    m = OsuMapObj()
    m.readFile("file.osu")
    plt.style.use('dark_background')
    npsPlot(m, "npsOsu.png", binSize=500)

def qua(self):
    m = QuaMapObj()
    m.readFile("file.qua")
    plt.style.use('dark_background')
    npsPlot(m, "npsQua.png", binSize=1000)

def sm(self):
    s = SMMapSetObj()
    s.readFile("file.sm")
    plt.style.use('dark_background')
    npsPlot(s.maps[0], "npsSm.png")

```

That's it.

## Parameters

### binSize

Unit in milliseconds

The larger the binSize, the smoother the NPS chart, but it loses detail, vice versa.

Defaults to 1000,

### widthPx/heightPx/dpi

These define the output image properties