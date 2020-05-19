# StepMania to osu!
```
sm = SMMapSetObject()
sm.readFile("file.sm")
osuMapSet = SMToOsu.convert(sm)
for i, osuMap in enumerate(osuMapSet):
    osuMap.writeFile(f"fileOut{i}.osu")
```
📝 Note that SM files are always mapsets, therefore a conversion will result in a list of `osuMap`s

❗ I can guarantee the offset will be wrong, fix it manually

# osu! to StepMania
```
osu = OsuMapObject()
osu.readFile("file.osu")
sm = OsuToSM.convert(osu)
sm.writeFile("file.sm", alignBpms=True) # Unless your map only has 1 BPM, always use alignBpms = True
```
📝 Note that SM files are always mapsets, this conversion will result in multiple mapsets regardless

❗ I can guarantee the offset will be wrong, fix it manually

## BEAT_ERROR_THRESHOLD
📔 For your knowledge, don't change unless you know what is going on.

Default = 5.0

This the amount of beats searched before the current misaligned BPM to check for an existing BPM to amend instead of append.

## BEAT_CORRECTION_FACTOR
📔 For your knowledge, don't change unless you know what is going on.

Default = 0.001

This is the largest amount of positive beat error before an append happens.