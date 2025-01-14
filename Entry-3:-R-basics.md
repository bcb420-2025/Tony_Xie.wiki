Expected time for completion: 5 hours

# Installing R/RStudio and Docker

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
