# Plots

Note the utility of the `table()` function -> given a vector, it transforms it  by mapping item -> #occurrences. It outputs something of type `table`...

The histogram `breaks` parameter is only a suggestion when given as a single number. You can also give it through `seq`, though

Note that `rug` and `stripchart` can add tickmarks.

And assigning the output of hist() or plot() is really assigning them the values used for construction. 

Breaks have to span the entire range, be careful

## Colours

Can be specified through number (0 to 8 for the basic ones), name, hex-triplets as rgb and through colour palettes. 

For RGB, 6 digits of hex-decimal. Note that col2rgb converts a colour name to rgb values (from 0 to 255), and rgb() converts rgb values (in intensities from 0 to 1) to hex code.

So, to convert "red" to hex-code:

```
rgb(t(col2rgb("red"))/255)
```

There are actually 4 values (note)... the fourth is for transparency. 

Also, you can use densCols() to create density-dependent colour plots (that look really cool). 

## the par() function
- multiple plots in one window (mfrow, mfcol, mfg)
- margin layout
- position of plot in figure
- returns the old parameters

## Other notes:

- reverse a plot's limits to flip it around
- pch is points -> there are also a lot of text options...

# General review:

Remember that the `all` and `any` functions take boolean vectors as input. Also, treat matrices almost just like data frames. 

`t()` is for transposing a matrix. 

## Important notes on regex

- `^` for at the front
- `$` for at the end (so use both to define an exact match)
- `?` for 0 or 1
- `+` for one or more
- `*` for zero or more

`(..)+` matches to "..", "....", but not "..."

Nature of the characters
- `[abc]` choose one of them
- `[a-z]` any character within a to z
- `\\d` digit
- `\\w` "word" character

^ inside the start bracket means "not" !!!

The way that gsub works in relation to the `*`, `+` and `?` operators is a little strange: it takes the maximum.

By convention, for log, use log2.

There are multiple ways to add columns to data frames -> the best is probably using $, but you can also use cbind. 

Use which() and length combined to quantify the number of true results (be careful)
