**I keep records of my alignment data nicely organized in a spreadsheet.  Can I upload that information directly into my TSS object?**

Yes, this is possible and in fact a good way to keep order if you have multiple experiments or samples to keep track of.
Consider the following example:

1) Create the file `bamf.tsv` in your working directory:

```bash 
SAMPLE	ReplicateID	FILE
sample1-rep1	1	/home/vbrendel/gitwd/TSRchitect/inst/extdata/bamFiles/sample1-rep1.bam
sample1-rep2	1	/home/vbrendel/gitwd/TSRchitect/inst/extdata/bamFiles/sample1-rep2.bam
sample2-rep1	2	/home/vbrendel/gitwd/TSRchitect/inst/extdata/bamFiles/sample2-rep1.bam
sample2-rep2	2	/home/vbrendel/gitwd/TSRchitect/inst/extdata/bamFiles/sample2-rep2.bam
```


```R
library("TSRchitect")
  
extdata.dir <- system.file("extdata/bamFiles", package="TSRchitect")
test.Obj <- loadTSSobj(experimentTitle="Code example", inputDir=".", isPairedBAM=TRUE, isPairedBED=TRUE, sampleSheet="bamf.tsv", sampleNames="", replicateIDs=0)

show(test.Obj)
```

**Can I add data to an existing TSS object or combine different TSS objects?**

Yes, quite easily so.