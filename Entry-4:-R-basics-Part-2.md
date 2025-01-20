# Finishing up Data frames

### Just some more thoughts I forgot to record in the previous session:

Task 17: Modifying the row name of a data frame is the same as changing the item within a vector (since rownames() is, in fact, a vector.) This means I can use subsetting principles to change certain rows as I wish. 

# Lists

Estimated time: 10 minutes

Introduced to the strsplit() function. Note that strsplit takes in a string and a delimiter to "split by". If the delimiter is "", then the string is returned as a character vector. 

Task 19:

Note the use of lapply to apply a function to every element within a list. Call lapply in the form of:
```
lapply(x, fun)
```
where `x` is the list and `fun` is the function to apply. Note that lapply passes list elements into the first parameter in `fun`. So, each of my list's entries is a list, and I want to retrieve the `size` attribute from each of these sublists, I would use the following command:
```
lapply(x, function(x){ return(x$size) }
```

# Subsetting

Note that the `order()` function only works on vectors. You can sort a data frame by row based on a particular column with the following:

```
df[order(df$column),]
```

Now here's an interesting example I wanted to note down from the `subsettingPractice.R` document in the R basics notes for this course. We were first given a dataframe of animals, in which one of the categories was "legs" and another as "type". 
``` 
dat$type <- dict[as.character(dat$legs)]
```
was used to generate animal types based on names (hence the character conversion).

Remember how to call seq:
```
seq(1, 50, by = 2)
```
returns a vector of numbers from 1 to 49, with a spacing of 2. 

For `sample()` replacement, by default, is off, so you could give a random order of rows if you wanted to, using this. Row names are by default labelled by numbers (but are type char), so you could rearrange them back into order after random displacement with the following:
```
df <- df[order(as.integer(rownames(df))),]
```
Although `df[c(1,1,1),]` stacks, `df[c(-1,-1,-1)] doesn't...

Use the "apply" function to get something across a row or a column. To select for only rows that have a maximum value above 1 between columns 4 and 8, you could do:
```
dat[apply(dat[,4:8], 1, max) > 1, ] 
```

Be careful, you can either select for rows or columns using apply on data frames. Also, see `any` and `all` functions. `any` is the "or" operator, `all` is the "and" operator. To get rows where at least one value in columns 4, 5 and 6 is greater than 1.5, we could do:
```
dat[apply(dat[,4:6], 1, function(x){any(x > 1.5)})]
```
Note that we could also do:
```
dat[dat[,4] > 1.5 | dat[,5] > 1.5 | dat[,6] > 1.5,]
```
Some useful functions are grep and grepl:
```
grep("pattern", x) # indices
grepl("pattern", x) # boolean vector return
```
Note that grepl is probably more useful than grep, since it can be combined with "|" and "&". To search beginnings, use "^". 

Also, remember `strsplit()` and remember paste. To extract vowels (again, taken from subsettingPractice.R):
```
s <- "This is a random sentence"
s_vector <- unlist(strsplit(s, ""))
s_extracted <- s_vector[! s_vector %in% c("a", "e", "i", "o", "u")]
paste(s_extracted, collapse = "")
```

Interesting use case for name subsetting. First, get the column names of interest:
```
to_pick <- grepl("^A", colnames(dat))
```
Now, we select these columns for rows 1 to 5:
```
dat[1:5, to_pick]
```
`unique()` just returns unique elements. `duplicated()` returns an equal-sized boolean array.

`which()` is used for conversion. 

# Control Structures

These are useful for conditional expressions:
- all - evaluates if everything in a vector is TRUE
- any - if anything in a vector is TRUE
- exists - if the object exists
- is.character, is.factor, is.integer, is.null, is.na, is.nan, is.numeric, is.unsorted (interesting),is.vector

Note the differences between "|" and "&", which can return vectors of length grater than one, and "||" or "&&", which can short circuit

Always use vectorized operations if you can. If not possible, create the data structure of the necessary size before populating it. Do not dynamically do so. For example, do not do this:
```
N <- 100000
x <- runif(N)
y <- numeric()
for (i in 1:N){
    y[i] <- x[i]^2
}
```
Instead, do:
```
N <- 100000
x <- runif(N)
y <- x^2
```

Note that seq_along takes a vector or list or collection as input, and just returns 1 to the length of the input. If the length of the input is 0, it actually returns an empty vector though, unlike 1:0. 

Passing arguments to functions: parameter names can be the shortest string unique among the parameters...

You can define default parameters in relation to other parameters...

for instance, the "by" parameter in seq is by default defined as `(to - from)/(length.out - 1)`

There are two ways you can safeguard against functions missing parameters:
- introduce a default value
- use the missing() function to detect if a parameter is missing, and give the parameter a default value if true

It actually makes more sense to use the second option when you want to define a default dependent on the other parameters (i.e. what `seq` should've done). 

If the function is purely written in base R code, simply typing the function name will print all the code out. 

If you get something along the lines of "UseMethod", then, the function is a method in the R S3 OOP system. Then, use `methods(seq)`, and the classes that the method is available for will show up after the dot. You can type in getAnywhere(seq.default) to get the location of the function, or just seq.default to print it out. 

If you get .Call(C_) -> then it's a primitive compiled in C. And so you'll have to do a google search to see. 




 
