This will allow you to annotate a delimited file (such as the output of Proteome Discovered, MaxQuant, etc.) with a given reference annotation.

Example usage:

This is a simple usage where the header of the matching protein sequences will be appended to each row.

>python proteinInference.py -f /home/chris/ref/celegans/c_elegans.PRJNA13758.WS239.protein.fa -t /home/chris/Celegans_wt_peptides.csv

Our reference file appears as so, however:

> \>2L52.1	CE32090	WBGene00007063	Zinc finger, C2H2 type	status:Partially_confirmed	UniProt:A4F336	protein_id:CCD61130.1
> MSMVRNVSNQSEKLEILSCKWVGCLKSTEVFKTVEKLLDHVTADHIPEVIVNDDGSEEVV
> CQWDCCEMGASRGNLQKKKEWMENHFKTRHVRKAKIFKCLIEDCPVVKSSSQEIETHLRI
> SHPINPKKERLKEFKSSTDHIEPTQANRVWTIVNGEVQWKTPPRVKKKTVIYYDDGPRYV
> FPTGCARCNYDSDESELESDEFWSATEMSDNEEVYVNFRGMNCISTGKSASMVPSKRRNW
> PKRVKKRLSTQRNNQKTIRPPELNKNNIEIKDMNSNNLEERNREECIQPVSVEKNILHFE
> KFKSNQICIVRENNKFREGTRRRRKNSGESEDLKIHENFTEKRRPIRSCKQNISFYEMDG
> DIEEFEVFFDTPTKSKKVLLDIYSAKKMPKIEVEDSLVNKFHSKRPSRACRVLGSMEEVP
> FDVEIGY
>
> \>2RSSE.1	CE32785	WBGene00007064	status:Partially_confirmed	UniProt:A4F337	protein_id:CCD61138.1

Which is a lot to add to our file. We can optionally add a regex argument to only capture pieces of information we want. Suppose we just want the protein_id:

>python proteinInference.py -f /home/chris/ref/celegans/c_elegans.PRJNA13758.WS239.protein.fa -t /home/chris/Celegans_wt_peptides.csv --regex protein_id:([^\s]+)

Or we want the first identifier after the > and the protein id:

>python proteinInference.py -f /home/chris/ref/celegans/c_elegans.PRJNA13758.WS239.protein.fa -t /home/chris/Celegans_wt_peptides.csv --regex ^([^\s]+).+?protein_id:([^\s]+)

This will output entries such as:

> yVVLTGNQELKPLTAK	...	C01G6.1a CAA84633.1;C01G6.1b CAA84642.1

Where C01G61.A is our identifier after the >, and CAA84633.1 is our protein_id. And C01G6.1b CAA84642.1 corresponds to another protein in the reference that also matches.