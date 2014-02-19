The iBAQ calculation is part of the proteinInference script.

It can be used as such:

>python pythomics/scripts/proteinInference.py -f /home/chris/ref/celegans/c_elegans.PRJNA13758.WS239.protein.fa -t /home/chris/Chris_wt_peptides_psms.csv --ibaq

Which will perform protein inference, and calculate normalized iBAQ values for each discovered protein. By default, it will look for headers containing the word 'precursor' to find the columns which have precursor measurements. You can specify what columns have precursors as well with the --precursors argument, which accepts a comma separated list of columns such as --precursors 4,6,8,10.

The sample output for this is:

| Peptide | PSMS | Total Precursor Area | Proteins | Normalized Precursor Intensity | iBAQ |
| Peptide | PSMS | Total Precursor Area | Proteins | Normalized Precursor Intensity | iBAQ |
| Peptide | PSMS | Total Precursor Area | Proteins | Normalized Precursor Intensity | iBAQ |