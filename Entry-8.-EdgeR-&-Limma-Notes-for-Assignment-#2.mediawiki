__TOC__


<div style="padding:5px; border:1px solid #000000; background-color:#c7fbff; font-size:100%;">
<div style="font-size:100%;">
<div class = "time-estimate">
'''Time estimated:''' 
1h;   
'''taken:'''
1h;   
'''start & end date:'''
2020-02-24
'''reason: '''
Interesting, and but have done before
</div>
<hr>
<!-- ============================  -->


<font size = 10> <b>Objectives:</b><br /> </font>
* Top Term returned in each data source?
* How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
* How many genes from our query are found in the above genesets?
** Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
** Which of the 4 ovarian cancer expression subtypes do you think this list represents?
** Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?
* Links
** [https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt GeneList]
** [https://biit.cs.ut.ee/gprofiler/page/docs Good Background Information about gProfiler]

</div>
<!-- ============================  -->


<hr>


<font size = 30>'''Procedure/Progress''' </font>

=== 1. Top Term returned in Each Data Source ===

For GO:BP, it is ''' immune response '''.
<br>
For Reactome, it is ''' Immune System. '''
<br> 
For Wikipathways, it is ''' Allograft Rejection. '''

===2. Number of genes in Geneset and Query Genes in Geneset ===

GO:BP Immune Response has 2286 genes in the term, and the query had 280 genes and the query genes in the term was 280
<br><br>

REAC Immune System has 2146 genes in the term, and the query had 239 genes and the query genes in the term was 203.
<br><br>

WP Allograft Rejection has 88 genes in the term, and the query had 180 genes and the query genes in the term was 31.
<br><br>
===3. Result from Genesets between 5 and 200 genes in Size===

Now the top GO:BP term is '''Response to IFN gamma''', top REAC term is '''Immunoregulatory Interactions between a Lymphoid and a Non-Lymphoid Cell''', and top WP term is still '''Allograft Rejection'''.
<br><br>
Definitely the term has narrowed down from "Immune response" to a more specific and informative term.

===4. The 4 ovarian cancer expression subtypes the list represents. ===

This looks like a CD8+ cytotoxic T effector cell gene expression set to me. 

===5. Bonus: In which pathway is TFEC (ensembl gene id:ENSG00000105967) annotated and its associated term? ===

Back to 1 to 20000 term size, I can find Response to Stimulus (GO:0050896), Response to Stress (GO:0006950), Cellular Response to Stimulus (GO:0051716), and Positive Regulation to Biological Process (GO:0048518). 


REAC and WP do not have pathways with TFEC gene annotated.
<hr>
<b><font size = 30>'''Conclusion/Results''' </font></b>

I've learnt that restricting the number of genes in the term may give me a much more interesting result.

<hr>


<font size = "4">'''References'''</font>

<hr>
<references />
</div>


{{CC-BY}}