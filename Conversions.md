# Quaver

## To osu!
```
qua = QuaMapObject()
qua.readFile("file.qua")
osu = QuaToOsu.convert(qua)
osu.writeFile("file.osu")
```

## To SM
```
qua = QuaMapObject()
qua.readFile("file.qua")
sm = QuaToSM.convert(qua)
sm.writeFile("file.sm")
```

# StepMania

## To osu!
```
sm = SMMapSetObject()
sm.readFile("file.sm")
osuMapSet = SMToOsu.convert(sm)
for i, osuMap in enumerate(osuMapSet):
    osuMap.writeFile(f"fileOut{i}.osu")
```
📝 Note that SM files are always mapsets, therefore a conversion will result in a list of `osuMap`s

❗ I can guarantee the offset will be wrong, fix it manually

## To Quaver

```
sm = SMMapSetObject()
sm.readFile("file.sm")
quaMapSet = SMToOsu.convert(sm)
for i, quaMap in enumerate(quaMapSet):
    quaMap.writeFile(f"fileOut{i}.qua")
```

# osu!

## To Stepmania
```
osu = OsuMapObject()
osu.readFile("file.osu")
sm = OsuToSM.convert(osu)
sm.writeFile("file.sm", alignBpms=True) # Unless your map only has 1 BPM, always use alignBpms = True
```
📝 Note that SM files are always mapsets, this conversion will result in multiple mapsets regardless

❗ I can guarantee the offset will be wrong, fix it manually

## To Quaver

```
osu = OsuMapObject()
osu.readFile("file.osu")
qua = OsuToQua.convert(osu)
qua.writeFile("file.qua")
```

# Annex
These are FYI, if it doesn't make sense, it's normal.

## BEAT_ERROR_THRESHOLD
📔 For your knowledge, don't change unless you know what is going on.

Default = 5.0

This the amount of beats searched before the current misaligned BPM to check for an existing BPM to amend instead of append.

## BEAT_CORRECTION_FACTOR
📔 For your knowledge, don't change unless you know what is going on.

Default = 0.001

This is the largest amount of positive beat error before an append happens.