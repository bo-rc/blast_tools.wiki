Welcome to the blast_tools wiki!

# The PSIBLAST [paper](http://www.ncbi.nlm.nih.gov/pubmed/9254694)
`PSI-BLAST`: Position-Specific Iterated BLAST. 
* runs at approximately the same speed per iteration as gapped BLAST, but in many cases is much more sensitive to weak but biologically relevant sequence similarities.
*  The BLAST algorithm is easily generalized to use
an arbitrary position-specific score matrix in place of a query
sequence and associated substitution matrix. Accordingly, we
have automated the procedure of generating such a matrix from
the output produced by a BLAST search, and adapted the BLAST
algorithm to take this matrix as input. 

BLAST is heuristic.

The threshold parameter:
* higher: faster but more probable to miss week similarities.

## Statistical Preliminaries
***High-scoring Segment Pairs*** (HSP): locally optimal alignments.

The normalized score S<sup>'</sup>= [(lambda * S) - ln(K)]/ln(2)
* *lambda* and *K* are calculable parameters.
* units in **bits**

***E value***: E = N/2<sup>S<sup>'</sup></sup>
* N = n * m, is the search space size in residues.
* e.g.: a protein of 250 residues against a database of 50M residues
 * marginally significant E-value can be 0.05
 * a normalized score of 38 bits is necessary
* this theory most likely is also valid for *gapped local alignments*.

