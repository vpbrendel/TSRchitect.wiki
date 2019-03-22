**I keep records of my alignment data nicely organized in a spreadsheet.  Can I upload that information directly into my TSS object?**

Yes, this is possible and in fact a good way to keep order if you have multiple experiments or samples to keep track of.
Consider the following example:

1) Create the file `bamf.tsv` in your working directory (assuming you installed TSRchitect in your home directory; note that the whitespaces in the file need to be tabs):

```bash 
SAMPLE	ReplicateID	FILE
sample1-rep1	1	~/TSRchitect/inst/extdata/bamFiles/sample1-rep1.bam
sample1-rep2	1	~/TSRchitect/inst/extdata/bamFiles/sample1-rep2.bam
sample2-rep1	2	~/TSRchitect/inst/extdata/bamFiles/sample2-rep1.bam
sample2-rep2	2	~/TSRchitect/inst/extdata/bamFiles/sample2-rep2.bam
```

2) Now run the following R code:

```R
library("TSRchitect")
test.Obj <- loadTSSobj(experimentTitle="Code example", inputDir=".", isPairedBAM=TRUE, isPairedBED=TRUE, sampleSheet="bamf.tsv", sampleNames="", replicateIDs=0)

show(test.Obj)
```
This should have loaded all the samples as specified.

<hr>

**Can I add data to an existing TSS object or combine different TSS objects?**

Yes, quite easily so.