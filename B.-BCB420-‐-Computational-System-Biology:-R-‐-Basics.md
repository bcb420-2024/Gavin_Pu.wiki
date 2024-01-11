**Objective**

Read the R - Basics book. Take notes on it.

Time Estimated: 1 h; Taken: 1.5 h; Date Started: 2024-01-10; Date Completed: 2024-01-11

### Progress

**Installing R and RStudio**

* No need to directly install either. RStudio can be run on a Docker container.
* Containers are instances of images. Each container is a self-contained running system.
* Command to run the Docker container once you are inside of the directory where you want to store code:

    ```sh
    docker run -e PASSWORD=changeit --rm -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
    ```
* Basic R functions (that I didn't know already)
    * `search()` - show all currently attached packages
    * `ls("package:<package>")` - list all functions in a package
    * `data(package = "<package>")` - list all datasets in a package
    * `requireNamespace("<package>", quietly = TRUE)` - returns a logical value denoting whether the package is installed

**Setup R to Work With It**

* The `.Rprofile` script contains code that is run automatically on startup.
* The workspace stores all R objects and any loaded packages and scripts. Workspaces can be saved into `.RData` files. Workspaces can also be saved whenever you quit R so that they can be loaded during the following R session, but this is not a good idea.

**Console, Scripts and Notebooks**

* The console can directly execute any command. This is good for playing around with code or trying to understand what code does. When developing actual code, make sure to write code in a script.
* R Notebooks combine scripts with the ability to include text and images.

**Basics of R Syntax**

* Basic arithmetic operations: `+`, `-`, `*`, `/`
* Exponents: `^`, modulo: `%%`, integer division: `%/%`
* Logical operators:
    * Comparing two values: `==`, `!=`, `>`, `>=`, `<`, `<=`
    * AND: `&`, OR: `|`, NOT: `!`
* Use `<-` to assign a value to a variable.

**R Scalars and Vectors**

* Scalars are single values, vectors are ordered sequences of scalars with the same data type.
* Each scalar type has a mode.
    * Booleans have the mode logical.
    * Integers, floats, and complex numbers have the mode numeric.
    * Strings have the mode character.
    * Other modes include list, function, and expression.
* To store a single number as an integer, add an "L" directly after the number.
* `c(...)` - concatenate elements into a vector
* `length(<vector>)` - get the number of elements in a vector
* `vector[index]` - extract a single element from a vector at the given index
    * The index can also be a vector containing multiple indices to extract.
    * Items can be excluded from the subset using negative indices.
    * You can also use a logical expression to extract only the elements that make the expression evaluate to `TRUE`.
    * For named elements, you can extract by name using a string containing the name of an element.
* Vectors can grow and shrink as required. Adding to an index past the current last index of a vector will fill intermediate spots with `NA`.

**Subsetting and Filtering R Objects**

* `[` - extract one or more elements
* `[[` - extract one element
` `$` - extract one named element
* `order(<vector>)` - returns indices showing how to sort a vector

**Control Structures of R**

* The difference between the single operators `&` and `|` and the double operators `&&` and `||` is that the single operators are vectorized while the double operators stop at the first `FALSE`. Use the double operators in control structures.

**R Functions**

* Example of a default parameter: `function(x = TRUE)`
* `missing(<parameter>)` - returns `TRUE` if the parameter is missing

**R Coding Style**

* Always be explicit.
* Use lots of comments that explains why code was written in a certain way.
* Avoid using `library()` to import all functions.
* Limit lines to 80 characters.
* Use functions instead of repeating code.
* Nesting more than three levels deep indicates that you should rewrite code.
* End code with an `# [END]` comment.

### Conclusion and Outlook

* Lots of information about R, a good amount of which I already knew.
* Most unfamiliar topic for me was customizing the colours of R plots using palettes.
* How much should we know about the difference between modes, types, and classes?
