FAQ / troubleshooting tips.

# Using `subfig` / `subcaption`

If you're having issues with getting figure numbers to appear with `subfig` / `subcaption`, try using the following:

```
\usepackage{subcaption}
\captionsetup[figure]{labelformat=simple, labelsep=colon}
```

(see [here](https://github.com/anishathalye/gemini/issues/2) for more information)