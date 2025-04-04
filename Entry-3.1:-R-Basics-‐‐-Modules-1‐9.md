# Module 2: Installing R/RStudio and Docker

Expected time for completion: 30 min
Actual time worked: 30 min
Time between start and completion: 30 min

- downloading R and RStudio is **not** necessary to run R/RStudio through docker
- docker's advantage to control the version of the packages used and the environment that the pipelines run in

More docker advantages:
- consistent environemnts
- test modifications without disrupting current workflow

Terminology
- containers are instances of images, which are built form dockerfiles
- everything in containers are erased when gone (almost like functions on a stack) -> volumes are needed to map host drives to container drives using "-v"
-v `hostpath`:`containerpath`

On packages:
- open a window to see all installed packages:
`library()`
- details of a package
`library(help="seqinr")`
- install packages:
`install.packages`
- see currently loaded ones:
`search()`
- open a window to see _function_ utility:
`?function`
(do the same to see datasets, remember)
- see all functions in a package:
`ls("package:seqinr")`

NOTE:
- to not produce an error when trying to download packages and the package already exists:
```
if (! requireNamespace("seqinr", quietly = True){
   install.packages("package_of_interest"
}
```
Think of `requireNamespace` just as a wrapper for `loadNamespace` that returns a boolean. Failure to load means that it doesn't exist, so we install it. 

`sos::findFn("moving average")` just for searching

# Module 3: Setting up R to work with it

Expected time for completion: 30 min
Actual time: 30 min
Time between start and completion: 30 min

- completed task 6, created a new project (through the docker-based RStudio) based on the intro git hub repository provided 
- remember the `getwd()`, `setwd()` and `list.files()` commands
- try not to save the workspace (variables, data, packages etc. loaded into the current session) -> maybe overwritten with a corrupted version

Workspace-related:
- ls lists all the current objects in workplace
- save items via `save(<item_to_save>, file = "tmp.RData")
- rm to remove item from the workspace
- "load(tmp.RData)" to get original workspace
- try rm(list=setdiff(ls(), <item_to_keep>)), to remove all but one item

# Modules 4, 5, 6

Estimated time: 30 min
Actual time for completion: 30 min

- Use scripts -> accurate record of the procedure
- RNotebooks are even more comprehensive

`apropos()`
- `apropos("med")` to find functions with keyword "med"
- `apropos("med$")` for ending with "med"
- `apropos("^med")` for beginning with "med"
- turns out this isn't case sensitive

### Reproducible environments

Required packages, data, code and description for R environment

packages at the top (maybe loaded with `library`)
sessionInfo() to get R envinronment

### Basic syntax

- exponents are `2 ^ 3`, not `2 ** 3`
- modulo is `%%`, not `%`
- `%/%` is integer division
- interesting: `(numbers <- sample(1:20, 5))` prints it out to the console in addition to assignment

Task 12:
1. `lastNum < 6 | lastNum > 10`
2. `lastNum >= 10 & lastNum < 20`
3. `((((((lastNum / 7) * 10) - (((lastNum / 7) * 10) %/% 1)) / 10) * 100) %/% 1) ^ (1/3) == 2`

The last one is quite a mouthful, shows the usefulness of integer division in shaving off decimal points. 

# Chapter 7, 8, and 9

Estimated time: 30 min

## Scalars:

- vectors are "ordered sequences of scalars:
- matrices are "one or more dimensional" vectors

Technically, scalars are jsut vectors of length 1...
- `typeof()` is more specific than `mode`, in which typeof(1) is double but mode(1) is numeric
- to get integer, use "L", ex. "3L", or `as.integer()`

- function without parentheses just gives function
- not quite sure why as.numeric("pi") gives a warning but not as.numeric(pi)
- any non-zero numeric coerced into logical takes on value `TRUE`, but non-numerics can't take on anything (NA, but still logical class)

### What I've associated with "empty" values
- NaN actually has mode numeric... just no value associated with it
- NA is a logical, actually... (makes sense, logicals can be coerced to anything) 
- NULL is the true null

### More fun facts about numbers:
- generation from a range, e.g. `1:4`, creates integers, not floats..., so they are equal when you compare via "==", but not identical
- but for `c(1,2,3)`, floating point numbers are used

## Vectors
- items in vectors must be same type -> if not inputted that way, will be silently coerced
- remember raw < logical < integer < double < complex < character < list
- note that the above are types, not modes...

### Head, Tail, and Length
- head(myVec, 1) gets the first item from myVec

### Ranges and Subsetting (index-like)
- you can even do `myVec[1:4]` to get the first 4 items
- seq(from=2, to=6, by=2)
- input whatever integer vector into the square brackets and it'll return them
- negative integers -> means to not include the items at the particular indices

### Boolean subsetting in particular
- boolean expression on vectors return boolean expression of same length (the other argument can be a vector of the same length or a scalar)
- when you input boolean vector of same length into square brackets, returns the values from indexes that are TRUE (so you're specifying the indices by position, not direct index number)
- when the boolean is smaller, cycles it
- "[" just means to extract or replace parts of an object

### Name subsetting
- can do single name, but also names contained in a vector
- names are known as attributes, and can be extracted with `names()`

### More misc. vectors
- vectors can grow and shrink -> you can specify `x[4] <- 5` even when there are only two values in x. The intermediates are temp. filled with NA
- the fibonacci example -> adding up the last two numbers
- vectorized operations are highly efficient
- BE CAREFUL of the features where a vector of length 1 is substituted with a range:
```
x <- 8
sample(6:x)
x <- 6
sample(6:x)
```
- problems with seq, as well as diag and runif

### Matrices
- are just vectors for which multiple dimensions have been defined
- note that you should use dim(), rather than nrow and ncol, which limit you only to 2 dimensions
- alternatively, glue together rows using rbind, or colums using cbind
- indexing by separating row and column using ",", where `matrix[1,]` pulls the first row and `matrix[,2]` pulls the second column
- for three dimensional matrices: `matrix[1,,]`
- and the same subsetting rules apply in each dimension

## Data Frames

- make sure stringsAsFactors = FALSE when reading a data frame as a table

### Extraction
- data frame indexing is still the same way (to get the first column, use df[,1])
- extract a single column, it's a vector
- extract one or more rows or more than 1 columnn and it's still a DF
- remember, you can still subset by name and boolean
- data frames honestly kind of feel like matrices a little bit (you also use rbind and cbind)
