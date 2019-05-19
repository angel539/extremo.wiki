```R
sorensen <- read.csv('file.csv', sep=";", header=T)
row.names(sorensen) <- sorensen$Subject #example
sorensen <- sorensen[,2:21]
sorensenMatrix <- data.matrix(sorensen)
rownames(sorensenMatrix) <- c("list of row names...")
pdf(file="sorensenIndex.pdf")
dev.off()
heatmap(sorensenMatrix,xlab="Subject",ylab="Subject",main="DSC (fMM)")
```

Next, we present the answers provided by the participants of the experiment in the [questionnaire](http://angel539.github.io/extremo/docs/general.pdf) handed out in the experimental group for measuring the usability of the tool (in PDF):

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-SUS.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-sus.png" alt="download virtual box" height="100">
</a>
</p>

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/excels/experimental-group-sus.xlsx">
Download the data in Excel
</a>
</p>

***

In addition, we present the answers provided by the participants of the experiment in the [questionnaire](http://angel539.github.io/extremo/docs/specific.pdf) handed out in the experimental group for measuring the utility of the main features of the tool (in PDF):

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Specific-Score.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-specific.png" alt="download virtual box" height="100">
</a>
</p>

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/excels/experimental-group-specific.xlsx">
Download the data in Excel
</a>
</p>

***

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Cronbach-Alpha.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-cronbach-alpha.png" alt="download virtual box" height="100">
</a>
</p>

And the results obtained for the psychometric evaluation of the SUS Score based on two-factors:

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Psychometric-Evaluation.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-psychometric.png" alt="download virtual box" height="100">
</a>
</p>

Comparison SUS Score and Specific Evaluation:

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Comparison-SUS-Specific.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-comparison.png" alt="download virtual box" height="100">
</a>
</p>

Positives and negatives aspects:

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Positives-and-Negatives.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-positives-negatives.png" alt="download virtual box" height="100">
</a>
</p>

Promoter Analysis:

<p align="center">
<a target="_blank" href="https://github.com/angel539/extremo/blob/gh-pages/user-experiment-results/Experimental-Group-Promoter-Analysis.pdf">
<img src="https://github.com/angel539/extremo/blob/gh-pages/images/user-experiment/results-experimental-group-promoter.png" alt="download virtual box" height="100">
</a>
</p>