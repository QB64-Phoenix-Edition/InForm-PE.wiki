The ShowPercentage property allows a progress bar's Caption property to show in the bar's area. You embed the actual percentage by using the placeholder `\\#`.

Example:

```vb
Control(ProgressBar1).ShowPercentage = True
Caption(ProgressBar1) = "Loading: \\#%"
```

## Applies to

* [[Progress bar]]
