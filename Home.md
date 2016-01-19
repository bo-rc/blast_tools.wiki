Welcome to the blast_tools wiki!
# [Glossary](http://www.ncbi.nlm.nih.gov/books/NBK62051/)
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

The threshold (*T*) parameter:
* higher: faster but more probable to miss week similarities.

## Statistical Preliminaries
***High-scoring Segment Pairs*** (HSP): locally optimal alignments.

The normalized score S<sup>'</sup>= [(λ * S) - ln(K)]/ln(2)
* *λ* and *K* are calculable parameters.
* units in **bits**

***E value***: E = N/2<sup>S<sup>'</sup></sup>
* N = n * m, is the search space size in residues.
* e.g.: a protein of 250 residues against a database of 50M residues
 * marginally significant E-value can be 0.05
 * a normalized score of 38 bits is necessary
* this theory most likely is also valid for *gapped local alignments*.

## Refinement of the basic algorithm
The central idea of the BLAST algorithm is that a statistically
significant alignment is likely to contain a high-scoring pair of
aligned words. 

*The algorithm*:
* choose a sequence comparison matrix.
* scan the database for *words* that score at least *T*
 * typical word is length of 3 for proteins
 * found aligned word pair is a *hit*
* check whether each *hit* can be reported.
 * by extending the *hit* in both directions and check the score.
 * >90% utilization of BLAST's exe time.
  * *optimization*: do extension only when two non-overlapping hits are within distance *A* on the same diagonal.

### Iterative Application
Database searches using position-specific score matrices, also
called profiles or motifs, often are much better able to detect weak
relationships.

The construction of a position-specific score matrix is a
multi-stage process, and at each stage a choice must be made
among a number of alternative routes. 

#### Score matrix architecture

Position-specific protein score matrices draw their power from two sources:
* amino acids are allowed to occur at various pattern positions.
* relatively precise definition of the boundaries of important motifs. 
 * lowers the random noise.

*Challenges*: there are many obstacles to automating well the delineation of a set of motifs from the output of a database search:
* The query sequence may contain a variety of different domains, and share different subsets of them with different proteins in the database. 
* defining the proper extent of even a single motif may be challenging.

##### PSI-BLAST design

The PSI-BLAST decides to forgo the potential advantages of derive profiles *locally*:
* each matrix we construct has length precisely equal to that of the original query sequence.

The PSI-BLAST employs the same gap scores for every iteration.
* because there is no good theory for deriving gap costs from a multiple alignment.

Given a multiple alignment, the PSI-BLAST assigns smaller weights to closely-related sequences.
* those closely-related sequences carries little extra information than a single member.

## Use PSI-BLAST
Once a given database sequence has been used in the
generation of a position-specific score matrix, low E-values for
this sequence are virtually guaranteed in future iterations.

E-value <0.01 is good enough.
* this is the default.

> The actual Synechocystis sp. DNA ligase (77,78) is found by
PSI-BLAST on the 13th iteration, with an E-value of 0.002.

* so, over 10 iterations??

When a very large number of statistically significant
alignments was found, BLAST would typically report only the top
scoring 500. These alignments, however, might all involve one
domain of the query that occurred frequently within the database.
Interesting but weaker relationships to other regions of the query
might simply be forced off the bottom of the list. 
* limited the number of alignments reported that involve each
region of the query.
 * How??

PSI-BLAST performs three distinct operations: it constructs a
multiple alignment from BLAST output data; it processes this
alignment into a position-specific score matrix; and it uses this
matrix to search the database. 
* A researcher may wish, however, to
bypass the first two of these operations, and provide a score matrix
as query directly to PSI-BLAST. 
 * How to construct a score matrix?

PSI-BLAST imposes strict scaling rules on the matrices it generates,
permitting the use of precomputed λ<sub>g</sub> to assess significance. 
* be careful when customize PSI-BLAST protocol: avoid invaliding PSI-BLAST's preconditions.

### Inner-loop iteration
After the initial BLAST run, or a later PSI-BLAST iteration, 
Rather than coalescing all the pairwise alignments that pass the
threshold immediately into a multiple alignment, the most
significant among them can be used to build an initial multiple
alignment and associated position-specific score matrix, which
can then be used to rescore and realign database sequences that
received lower scores. 
* Weaker pairwise alignments, that may be somewhat inaccurate, can be
improved and perhaps extended before they are incorporated into
the evolving multiple alignment.
* Unrelated sequences that
received chance high scores can have their scores downgraded by
an improved matrix, and perhaps be rejected before they are
included in the alignment. 
* Related sequences that received
relatively high alignment scores, but missed the threshold for
inclusion, can have their scores increased, and perhaps be
included in the multiple alignment.

> Preliminary studies suggest this line of development
to be a fruitful one.

# BLAST+
[BLAST+ Paper](https://www.ncbi.nlm.nih.gov/pubmed/20003500?dopt=Citation)

[SRC](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)

## Masking
To avoid low-complexity regions and interspersed repeats.

Query masking mode:
* *hard masking*: replaces the masked portion
of the query by X's or N's for all phases of the search. 
* *soft masking*: makes the masked
portion of the query unavailable for finding the initial
word hits, but the masked portion is available for the gapfree
and gapped extensions once an initial word hit has
been found.

Masking the database:
* Masking information
is stored as a series of intervals.
* Currently, database masking
consists of skipping masked portions of the database during
the scanning phase, but it is still possible to extend
through masked portions of the database; as such, database
masking is analogous to soft-masking a query.

New command-line applications have been developed
using the NCBI C++ toolkit.

transmembrane and coiled-coil regions are not masked by NCBI BLAST tools and therefore will give a spurious, non-homologous hits. You have to detect them and mask them yourself.
* simpler repetitive sequences are masked in the algorithm.

 A specialized tool, such as WindowMasker
[19] or RepeatMasker [10], can provide masking information
for a single-species database when it is created, and it
becomes unnecessary to mask every query.

Adding masking
information to a BLAST database is a two step process.
A file containing masking intervals in either XML or ASN.1
format is first produced, and then the information is
added to the BLAST database. 

***how to produce a masked database?***

* mycoplasma
* gram-positive bacteria
* all prokaryotes



