This allows you to specify an enzyme to digest a given fasta file.

If we wanted to digest a protein fasta file with trypsin, it goes as such (note trypsin is the default, but I am specifying it anyways):

>python fastadigest.py --enzyme trypsin --file /home/chris/ref/refseq62.faa --out /home/chris/ref/refseq62_trypsin.fasta

Which outputs something like:

> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:1 <br>
> YNMSNADYEILEATIVK<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:2 <br>
> FSGAFYFATTVITTIGYGHSTPMTDAGK<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:3 <br>
> VFCMLYALAGIPLGLIMFQSIGER<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:4 <br>
> MNTFAAK<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:5 <br>
> FLTMNTEDER<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:6 <br>
> DEQEAILAAQGLVR<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:7 <br>
> VGDPTADDDFGR<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:8 <br>
> LPLSDNVSLASCSCYQLPDEK<br>
> \>gi|17536613|ref|NP_494333.1| Protein SUP-9 [Caenorhabditis elegans] Pep:9 <br>
> HTEPHGGPPTFSGMTTRPK<br>
> \>gi|17535787|ref|NP_495499.1| Protein SRD-59 [Caenorhabditis elegans] Pep:1 <br>
> SPATLDGLK<br>
> \>gi|17535787|ref|NP_495499.1| Protein SRD-59 [Caenorhabditis elegans] Pep:2 <br>
> IFLYNTSCVQIALITFAFLSQHR<br>
> \>gi|17535787|ref|NP_495499.1| Protein SRD-59 [Caenorhabditis elegans] Pep:3 <br>
> ...<br>

Where Pep: # refers to the tryptic peptide number obtained from that digested protein

Suppose I wanted to digest a whole genome nucleotide fasta:

>python fastadigest.py --enzyme trypsin --file /home/chris/ref/human/hg19.fa --out /home/chris/ref/hg19_trypsin.fasta --type nt --frame 6 --genome

Which would output:

> \>chr1 F:+1 Start:10147 End:10182 <br>
> PLTLTLTLTLT<br>
> \>chr1 F:+1 Start:10231 End:10263 <br>
> PLTLTLNPKP<br>
> \>chr1 F:+1 Start:10288 End:10329 <br>
> PQPQPQPQPQPQP<br>
> \>chr1 F:+1 Start:10330 End:10359 <br>
> PLTLTLTLP<br>
> \>chr1 F:+1 Start:10390 End:10446 <br>
> PLTPNPNPNPNPNPNPNP<br>
> \>chr1 F:+1 Start:10474 End:10512 <br>
> YPQPARPPGSDLR

Where the start and end coordinates correspond to either: the peptide which ends at a stop codon, or the peptide which ends at a tryptic cleavage site.


Suppose I wanted to digest a refseq nucleotide fasta:

>python fastadigest.py --enzyme trypsin --file /home/chris/ref/human/refseq62.fa --out /home/chris/ref/refseq62_nt_trypsin.fasta --type nt --frame 3

Which would output:

> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:1 <br>
> AEAAAGASGR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:2 <br>
> HHDSCEDAALPGR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:3 <br>
> ALHPARPAAR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:4 <br>
> GGRPADGGCPAVPAEGLWR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:5 <br>
> HLQQVEQSR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:6 <br>
> SQVQAIGEK<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:7 <br>
> VSLAQAK<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:8 <br>
> LQEYGSIFTGAQDPGLQR<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:1 Pep:9 <br>
> HRPLDER<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:2 Pep:1 <br>
> YVFLDPLAGAVTK<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:2 Pep:2 <br>
> THVMLGAETEEK<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:2 Pep:3 <br>
> LFDAPLSISK<br>
> \>NR_024540 gene=WASH7P F:+1 Orf:2 Pep:4 

Where the Orf is the given open reading frame and the Pep:# is the tryptic peptide in that ORF.