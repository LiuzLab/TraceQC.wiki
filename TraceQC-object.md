``` r
library(TraceQC)
library(fastqcr)
```

Three different files are required to create a TraceQC object.

-   `input_file`: It is a FASTQ file from an experiment of linage
    tracing experiment using CRISPR.

``` r
input_file <- system.file("extdata", "test_data",
                          "fastq", "example_small.fastq", package="TraceQC")
cat(readLines(input_file)[1:4], sep = "\n")
#> @SRR4842510.1284157 1284157 length=250
#> ATGGACTATCGTATGCTTACCGTAACTTGAAAGTATTTCGATTTCTTGGCTTTATATATCTTGTGGAAAGGACGAAACACCGGTAGACGCACCTCCACCCCACAAAGTGGGGTTAGAGCTAGAAATAGCAAGTTAACCTAAGGCTAGTCCGTTATCAACTTG
#> +
#> ACCBBFFFFF@FGGGGGFGGGGGHGDHFHHHHHHHHHHHHGHHGGHHHHHHHHHHHHHHHHHHGHGHHHHHHHGGGGGHHGGGGEGHHGGGGGHHHHHHGGGGGHFHGFFHGFGHHHHHHHGGHGHHHHHFHGGHHGHHHHHHHHHGGHHGGFGHHHHHHHF
```

-   `ref_file`: It is a text file that contains a construct (for
    reference) sequence.

``` r
ref_file <- system.file("extdata", "test_data", "ref",
                        "ref.txt", package="TraceQC")
cat(readLines(ref_file), sep = "\n")
#> ATGGACTATCATATGCTTACCGTAACTTGAAAGTATTTCGATTTCTTGGCTTTATATATCTTGTGGAAAGGACGAAACACCGGTAGACGCACCTCCACCCCACAGTGGGGTTAGAGCTAGAAATAGCAAGTTAACCTAAGGCTAGTCCGTTATCAACTTGAA
#> target 23 140
#> spacer 87 107
#> PAM 107 110
```

-   `input_qc_path`: A path to the
    [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
    file which is corresponded to `input_file`. It is possible to
    execute or bring the FastQC file outside the workspace, but if there
    has been no FastQC file yet, then it is possible to create it using
    `fastqcr` package. The package can be installed by using
    `install_external_packages`. To generate a FastQC file and get the
    path, the following lines are needed.

``` r
qc_dir <- tempdir() # It is possible to set the dir to another location.

# The first argument is a directory, not a path, 
# so if there are multiple FASTQ files in a directory, it doesn't have to run
# `fastqc` function multiple times.
fastqc(system.file("extdata", "test_data",
                   "fastq", package = "TraceQC"), 
       qc.dir=qc_dir)
# This function tell where the FastQC file which is corresponded to `input_file`.
input_qc_path <- get_qcpath(input_file, qc_dir)
```

After the required files are ready, running `TraceQC` will generate an
object.

``` r
obj <- TraceQC(input_file = input_file,
               ref_file = ref_file,
               fastqc_file = input_qc_path,
               ncores = 1)
#> Running an alignment between /home/jasper/R/x86_64-pc-linux-gnu-library/3.5/TraceQC/extdata/test_data/ref/ref.txt and /home/jasper/R/x86_64-pc-linux-gnu-library/3.5/TraceQC/extdata/test_data/fastq/example_small.fastq.
#> Alignment: 0.06 sec elapsed
#> Parsed with column specification:
#> cols(
#>   name = col_character(),
#>   seq = col_character(),
#>   ref = col_character(),
#>   score = col_double(),
#>   target_ref = col_character(),
#>   target_seq = col_character(),
#>   spacer_ref = col_character(),
#>   spacer_seq = col_character(),
#>   PAM_ref = col_character(),
#>   PAM_seq = col_character()
#> )
#> Reading: /tmp/RtmpT4TfnY/example_small_fastqc.zip
#> Running mutation event identification.
#> mutation event identification: 0.066 sec elapsed
```
