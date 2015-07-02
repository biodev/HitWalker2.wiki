First we retrieve the STRING protein-protein interaction data (CITATION), perform an initial thresholding to only keep the high confidence data and load it into Neo4j. We first need to make sure that the `neo4j-shell` command can reach the appropriate Neo4j database and that the latest version of `hwhelper` is installed.

    ## Loading required package: methods
    ## Loading required package: Biobase
    ## Loading required package: BiocGenerics
    ## Loading required package: parallel
    ## 
    ## Attaching package: 'BiocGenerics'
    ## 
    ## The following objects are masked from 'package:parallel':
    ## 
    ##     clusterApply, clusterApplyLB, clusterCall, clusterEvalQ,
    ##     clusterExport, clusterMap, parApply, parCapply, parLapply,
    ##     parLapplyLB, parRapply, parSapply, parSapplyLB
    ## 
    ## The following object is masked from 'package:stats':
    ## 
    ##     xtabs
    ## 
    ## The following objects are masked from 'package:base':
    ## 
    ##     anyDuplicated, append, as.data.frame, as.vector, cbind,
    ##     colnames, do.call, duplicated, eval, evalq, Filter, Find, get,
    ##     intersect, is.unsorted, lapply, Map, mapply, match, mget,
    ##     order, paste, pmax, pmax.int, pmin, pmin.int, Position, rank,
    ##     rbind, Reduce, rep.int, rownames, sapply, setdiff, sort,
    ##     table, tapply, union, unique, unlist, unsplit
    ## 
    ## Welcome to Bioconductor
    ## 
    ##     Vignettes contain introductory material; view with
    ##     'browseVignettes()'. To cite Bioconductor, see
    ##     'citation("Biobase")', and for packages 'citation("pkgname")'.
    ## 
    ## Loading required package: reshape2
    ## Loading required package: igraph
    ## Loading required package: rjson
    ## Preprocessing...
    ## Missing CONSTRAINT(s) for: StringID,StringID will build them first and continue with loading...
    ## Loading into Neo4j...

In addition we will keep a matrix copy for use in the prioritization functionality.

    ## NULL

We can then load the STRING ID to Entrez ID mapping file into Neo4j.

    ## Preprocessing...
    ## Missing CONSTRAINT(s) for: EntrezID will build them first and continue with loading...
    ## Loading into Neo4j...

Also load in gene symbol data for the entrez IDs. This will create a EntrezID -&gt; Symbol mapping with a relationship called REFFERED\_TO. This relationship will have a property called *synonyms* containing a list of all the synonyms for the given Entrez IDs.

    ## Preprocessing...
    ## Missing CONSTRAINT(s) for: Symbol will build them first and continue with loading...
    ## Loading into Neo4j...

    As it is also desired to relate pathway information to our base set of Entrez IDs we can then add in Pathway Commons (CITATION) pathway information, converted to Entrez IDs.  Here we will keep *database* as a property of the Pathway node and will only keep non-NA relationships with entrez IDs

    ## Loading required package: org.Hs.eg.db
    ## Loading required package: AnnotationDbi
    ## Loading required package: stats4
    ## Loading required package: GenomeInfoDb
    ## Loading required package: S4Vectors
    ## 
    ## Attaching package: 'S4Vectors'
    ## 
    ## The following object is masked from 'package:igraph':
    ## 
    ##     compare
    ## 
    ## Loading required package: IRanges
    ## 
    ## Attaching package: 'IRanges'
    ## 
    ## The following object is masked from 'package:Matrix':
    ## 
    ##     expand
    ## 
    ## The following object is masked from 'package:igraph':
    ## 
    ##     simplify
    ## 
    ## 
    ## Attaching package: 'AnnotationDbi'
    ## 
    ## The following object is masked from 'package:GenomeInfoDb':
    ## 
    ##     species
    ## 
    ## Loading required package: DBI
    ## 
    ## Preprocessing...
    ## Missing CONSTRAINT(s) for: Pathway will build them first and continue with loading...
    ## Loading into Neo4j...
