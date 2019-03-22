**I keep records of my alignment data nicely organized in a spreadsheet.  Can I upload that information directly into my TSS object?**

Yes, this is possible and in fact a good way to keep order if you have multiple experiments or samples to keep track of.
Consider the following example:

```R
library("TSRchitect")
  
extdata.dir <- system.file("extdata/bamFiles", package="TSRchitect")
test.Obj <- loadTSSobj(experimentTitle="Code example", inputDir=".", isPairedBAM=TRUE, isPairedBED=TRUE, sampleSheet="bamf.tsv", sampleNames="", replicateIDs=0)

show(test.Obj)
```

**Can I add data to an existing TSS object or combine different TSS objects?**

Yes, quite easily so.