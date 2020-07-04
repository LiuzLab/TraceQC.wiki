Data
----

The example object is generated using a FASTQ file that contains
randomly sampled 5,000 reads from Church’s data. \# We need to have a
citation!

A TraceQC object has five different elements, as it is seen in the
following output.

``` r
summary(example_obj)
#>               Length Class       Mode     
#> aligned_reads 10     spec_tbl_df list     
#> refseq         1     -none-      character
#> regions        3     data.frame  list     
#> qc            14     list        list     
#> mutation       6     data.frame  list
```

Plot construct
--------------

``` r
plot_construct(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/construct-1.png)

FastQC
------

### Per base quality

``` r
qc_plot(example_obj$qc, "Per base sequence quality")
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-3-1.png)

### Per sequence quality

``` r
qc_plot(example_obj$qc, "Per sequence quality scores")
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-4-1.png)

### Sequence length distribution

``` r
qc_plot(example_obj$qc, "Per base N content")
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-5-1.png)

Score distribution
------------------

``` r
plot_score_distribution(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/score-1.png)

Lorenz curve
------------

``` r
lorenz_curve(example_obj)
#> Warning: Removed 5 row(s) containing missing values (geom_path).
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/lorenz-1.png)

Number of mutations per barcode
-------------------------------

``` r
num_mutation_histogram(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-6-1.png)

Mutation types
--------------

``` r
mutation_type(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-7-1.png)

Mutation Hotspot
----------------

### Deletions

``` r
plot_deletion_hotspot(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-8-1.png)

### Insertions

``` r
plot_insertion_hotspot(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-9-1.png)

### Mutations

``` r
plot_point_mutation_hotspot(example_obj)
```

![](https://raw.githubusercontent.com/LiuzLab/TraceQC/master/wiki/Basic-Usage_files/unnamed-chunk-10-1.png)
