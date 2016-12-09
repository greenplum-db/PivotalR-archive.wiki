---------------------------

***This page is for the [master](https://github.com/madlib-internal/PivotalR/tree/master) branch only.***

***[Examples](https://github.com/madlib-internal/PivotalR/wiki/Example)***

***[Development Guide](https://github.com/madlib-internal/PivotalR/wiki/Development-Guide)***

***[PivotalR website](https://pivotalsoftware.github.io/gp-r/)***

Recent features added to [master](https://github.com/madlib-internal/PivotalR/tree/master):

* SVM wrapper function for MADlib

* LDA wrapper function for MADlib

* K-means wrapper for MADlib

---------------------------

PivotalR is an R package which you can download from [CRAN](http://cran.r-project.org/web/packages/PivotalR/index.html). However, [GitHub](https://github.com/madlib-internal/PivotalR) has the latest code, which may have more functionality but is less stable.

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

PivotalR is an R front-end to [PostgreSQL](http://www.postgresql.org/) and PostgreSQL-like databases like [Pivotal Greenplum](https://pivotal.io/big-data/pivotal-greenplum) and [Pivotal HDB/HAWQ](https://pivotal.io/big-data/pivotal-hdb).

When running on databases from [Pivotal](http://pivotal.io/), PivotalR utilizes the full power of parallel computation and distributed storage inherent in Greenplum and HDB/HAWQ, and thus gives the normal R user access to Big Data.  Users turn to PivotalR when they run out of memory on their R client.

### Machine Learning

PivotalR also provides an R wrapper for [Apache MADlib](http://madlib.incubator.apache.org/). MADlib is an open-source library for scalable in-database analytics. It provides data-parallel implementations of mathematical, statistical and machine-learning algorithms for structured and unstructured data. 

### Easily Exploring Data Using the Familiar R Syntax

PivotalR mimics the regular R syntax for manipulating `data.frame` to operate on the tables stored in the database. We try to make PivotalR's learning curve as smooth as possible. 

PivotalR also brings R's powerful graphical functionalities to Big Data stored in the database or in Hadoop.

### Quick Prototype of Data-Parallel Machine Learning Algorithms

PivotalR enables the user to create prototypes of machine learning algorithms quickly using regular R syntax. These prototypes acquire parallel computation power automatically when running on Greenplum or HDB/HAWQ. 

To proceed, first copy your R script then make changes to make the script runnable in PivotalR. The goal of PivotalR is to minimize the amount of changes that are needed to convert a normal R script to parallel R script.

[Here is an example PivotalR script](https://github.com/madlib-internal/PivotalR/wiki/Example).

### Minimizing the data flow between R and databases

<img src="https://github.com/madlib-internal/PivotalR/wiki/figure/class-hierarchy.png" alt="PivotalR class hierarchy structure" width="540" height="280" border="10" />

