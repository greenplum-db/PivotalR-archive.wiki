Here is a simple guide for developing wrapper functions of MADlib.

# Useful Utility Functions in PivotalR

#### `cbind`

#### `db.data.frame`

#### `as.db.data.frame`

#### `conn.id`

#### `names`

#### `delete`

#### `content`

#### `conn.eql`

#### `as.factor`

#### `eql`

# Useful Hidden Utility Functions in PivotalR

#### `.db.getQuery (query, con.id)`
Execute the query string in connection conn.id, returns a data.frame,
which is the result of the SQL query. The function .get.params is
preferred than this one. One should use .get.res function instead.

#### `.load.func (funcname, conn.id)`
Load a SQL function definition from `inst/sql/`

#### `.suppress.warnings (conn.id)`
Suppress all warnings, returns the original warning levels

#### `.restore.warnings (pre.warn)`
Restore the original levels

#### `.check.madlib.version (data, allowed.version=0.6)`
When MADlib version is smaller than allowed.version, raise an error

#### `.get.params (formula, data)`
Analyze a formula and get the dependent, independent and grouping
variables. Do pivoting if factor column is specified. Create
intermediate table for `db.Rquery` and `db.view` objects.

#### `.get.res (sql, tbl.output = NULL, conn.id)`

#### `.is.conn.id.valid (conn.id)`

#### `.unique.string ()`

#### `.strip (str, rm = "\\s")`

#### `.get.dbms.str (conn.id)`

# Useful R Code Snippets

#### Call a hidden function from commend line for testing
    PivotalR:::.unique.string()

#### Raise an error
    stop("We have ",
         "an error at line ", 365, "!")

#### Output a string
    cat("We have ",
        "a string here ", 365, sep = "")

** Join multiple strings
#+begin_src R
paste("We have", "something at", 365)
paste("We have ", "something at ", 365, sep="")
paste0("We have ", "something at ", 365)

a <- c(1,2,3)
paste(a, "is a", collapse=" + ", sep="")
#+end_src

** Exception handling
#+begin_src R
res <- try(.db.getQuery(sql, conn.id(x)), silent = TRUE)
if (is(res, .err.class))
    stop("Could not do the summary!")
#+end_src
.get.res already has exception handling built in.

** Set the result class
#+begin_src R
class(rst) <- "arima.css.madlib"
#+end_src

** Get the command call as a string
#+begin_src R
call <- deparse(math.call())
#+end_src

** Check whether an object belongs to a class
#+begin_src R
is(x, "db.Rquery")
is(res, .err.class)
is(res, "data.frame")
#+end_src

** Check whether an argument is missing
#+begin_src R
if (missing(j)) {
    stop("Error")
}
#+end_src
