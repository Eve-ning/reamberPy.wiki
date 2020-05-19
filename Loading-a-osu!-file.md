# Example
```
osu = OsuMapObject()
osu.readFile("file.osu")
```

That's it.

❗ Note that readFile will not clear previous data, so recreate a obj everytime you load another file

```
osu = OsuMapObject()
osu.readFile("file.osu")
# osu.readFile("file2.osu") # Don't do this
# Do this
osu2 = OsuMapObject()
osu2.readFile("file2.osu")
```