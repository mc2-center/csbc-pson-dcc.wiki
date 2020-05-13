Tracking notes and pointers for interacting with the NCBI API to retrieve information from GEO, SRA, etc.

### Finding BioProject associated with a SRA SRP ID

```r
library(rentrez)
lookup.srp <- function(srp) {
    r_search <- entrez_search(db="gds", term=paste0(srp, "[ACCN]"))
    r_search$ids
}

get.sra.bioproject <- function(srp) {
    ids <- lookup.srp(srp)
    if(length(ids) != 1) { stop("Got multiple ids\n") }
    gse.id <- entrez_summary(db="gds", id=ids)$accession
    get.gse.bioproject(gse.id)
}
```

```r
>   get.sra.bioproject("SRP212810")
[1] "PRJNA552370"
```

### Finding BioProject associated with a GEO GSE ID

```r
library(rentrez)
lookup.gse <- function(gse) {
    r_search <- entrez_search(db="bioproject", term=paste0(gse, "[BPRJ]"))
    r_search$ids
}

get.gse.bioproject <- function(gse) {
    ids <- lookup.gse(gse)
    if(length(ids) != 1) { stop("Got multiple ids\n") }
    entrez_summary(db="bioproject", id=ids)$project_acc
}
```

```r
> get.gse.bioproject("GSE133747")
[1] "PRJNA552370"
```

### Finding GEO GSE ID associated with a BioProject

```r
r_search <- entrez_search(db="gds", term="PRJNA429917[ACCN]")
```

```r
entrez_summary(db="gds", id=r_search$ids)$accession
[1] "GSE109171"
```

### Finding SRA SRP ID associated with a BioProject

```r
r_search <- entrez_search(db="bioproject", term="PRJNA429917[PRJA]")
```

```r
entrez_summary(db="bioproject", id=r_search$ids)$accession
[1] "GSE109171"
```