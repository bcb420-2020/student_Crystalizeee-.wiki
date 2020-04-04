__TOC__


<div style="padding:5px; border:1px solid #000000; background-color:#c7fbff; font-size:100%;">
<div style="font-size:100%;">
<div class = "time-estimate">
'''Time estimated:''' 
NA;   
'''taken:'''
4h;   
'''start & end date:'''
2020-02-03
'''reason: '''

</div>
<hr>
<!-- ============================  -->


<font size = 10> <b>Objectives:</b><br /> </font>
* Summarize the data preprocessing steps done to minimize bias in the bulk RNA seq data.
</div>
<!-- ============================  -->


<hr>


<font size = 30>'''Procedure/Progress''' </font>

=== 1. Low Count Filtering & Counts Per Million ===

Counts per million is a normalization method that multiplies each gene by N/10^6 where N is the number of fragments sequences in the library. This accounts for library size differences between samples. 
<br><br>
Genes that are expressed in only few of the samples are discarded as well, i.e. absent gene expression in most of the samples, as they provide very little evidence for differential expression.
<br><br>
Trimmed mean of M values is another way to normalize the samples based on data set. The premise here is that most genes are not differentially expressed. This normalization factor is derived from trimmed log fold changes M and trimmed absolute intensity A. By default, 30% of M is trimmed and 5% of A is trimmed. Then log2 normalization is done.
<br><br>
EdgeR, the package to analysis differential gene expression, assumes that mean gene expression level vs pooled gene-level variance models the negative binomial distribution. Fortunately, my data did follow this distribution.
<br><br>
I am definitely going to take more statistics course next school year.

<hr>
<b><font size = 30>'''Conclusion/Results''' </font></b>
<br><br>
I need statistics.
<hr>


<font size = "4">'''References'''</font>


<references />
</div>


{{CC-BY}}