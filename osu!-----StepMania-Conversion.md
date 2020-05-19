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