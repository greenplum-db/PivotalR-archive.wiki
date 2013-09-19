---------------------------

***This page is for [master](https://github.com/madlib-internal/PivotalR/tree/master) branch only.***

***[Examples](https://github.com/madlib-internal/PivotalR/wiki/Example)***

***[Development Guide](https://github.com/madlib-internal/PivotalR/wiki/Development-Guide)***

Newest features in [master](https://github.com/madlib-internal/PivotalR/tree/master)

* ARIMA wrapper function for MADlib

* Full support for HAWQ

* Better `delete` function

* Better organization of user manual

* A graphical user interface based upon package [`shiny`](http://www.rstudio.com/shiny/)

* `sample` with or without replacement

* `generic.cv` for cross-validation

* `generic.bagging` for bagging

* `crossprod` for multiplication of two matrices

* Full support for columns with array values

---------------------------

PivotalR is an R package, which you can download from [CRAN](http://cran.r-project.org/web/packages/PivotalR/index.html). However, [GitHub](https://github.com/madlib-internal/PivotalR) has the latest code, which has many more functionalities but is less stable.

### GUI

* Display the summary of a table in GUI

<img
src="https://github.com/madlib-internal/PivotalR/wiki/figure/gui_table.png"
alt="Table's summary view" width="810" height="400"
border="10" />

* Linear regression in GUI

<img
src="https://github.com/madlib-internal/PivotalR/wiki/figure/gui_linregr.png"
alt="Linear regression" width="810" height="400"
border="10" /> 

### Big Data

PivotalR is an R front-end to [PostgreSQL](http://www.postgresql.org/) and all PostgreSQL-like databases like  [Pivotal Inc.](http://gopivotal.com/)'s [Greenplum Database](http://www.greenplum.com/products/greenplum-database) (GPDB), [Pivotal HD](http://www.greenplum.com/products/pivotal-hd) / [HAWQ](http://www.greenplum.com/blog/dive-in/hawq-the-new-benchmark-for-sql-on-hadoop).

When running on the products of [Pivotal Inc.](http://gopivotal.com/), PivotalR utilizes the full power of parallel computation and distributive storage embedded in [Greenplum Database](http://www.greenplum.com/products/greenplum-database) or [HAWQ](http://www.greenplum.com/blog/dive-in/hawq-the-new-benchmark-for-sql-on-hadoop), and thus gives the normal R user access to Big Data.

### Machine Learning

PivotalR also provides the R wrapper for [MADlib](http://madlib.net/). [MADlib](http://madlib.net/) is an open-source library for scalable in-database analytics. It provides data-parallel implementations of mathematical, statistical and machine-learning algorithms for structured and unstructured data. The number of machine learning algorithms that MADlib covers is quickly increasing.

### Easily Exploring Data Using the Familiar R Syntax

PivotalR mimics the regular R syntax for manipulating `data.frame` to operate on the tables stored in the databases. We strive hard to make PivotalR's learning curve as smooth as possible. 

PivotalR also brings R's powerful graphical functionalities to Big Data stored in database or Hadoop.

### Quick Prototype of Data-Parallel Machine Learning Algorithms

PivotalR enables the user to create prototypes of machine learning algorithms quickly using the regular R syntax. These prototypes acquire parallel computation power automatically when running on GPDB or HAWQ. 

Thus, first copy your R script and then make proper changes to make the script runnable in PivotalR. The goal of PivotalR is to minimize the amount of changes that are needed to convert a normal R script to parallel R script.

See here for some examples.

### Minimizing the data flow between R and databases

<img src="https://github.com/madlib-internal/PivotalR/wiki/figure/class-hierarchy.png" alt="PivotalR class hierarchy structure" width="540" height="280" border="10" />

[The demo script of PivotalR](https://github.com/madlib-internal/PivotalR/wiki/Example)