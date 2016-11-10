Welcome to the CAFA3 wiki!

### Data
* AAindex data
    * location: /home/sukaew/CAFA3/aaindex/aaindex_table.csv.
        * The first row is the amino acid and the first column of each row is the index accession number.

* Training data, extracted from Swissprot DB. Following our work on CAFA2, we only consider these 'EXP', 'IDA', 'IPI', 'IMP', 'IGI', 'IEP', 'TAS', 'IC' [evidence codes](http://geneontology.org/page/guide-go-evidence-codes).
    * location: /home/sukaew/CAFA3/Swiss_Prot/Swissprot_sequence.tsv.gz 
        * This file contains only the id and the sequence
    * location: /home/sukaew/CAFA3/Swiss_Prot/Swissprot_evidence.tsv.gz 
        * This file contains the GO_id and GO-evidence type for each proteins.

* BLASTP data, blasted against Swissprot DB using BLOSUM45 matrix and cut-off E-value of 0.001 (extracting is in progress...)
    * location: /home/sukaew/CAFA3/blastp_result/ 
        * The files are in XML format. (Farrokh has a code working for CAFA2 that can extract top 50 hits.)

* delataBLAST data, blasted against CDD_delta DB using BLOSUM62 matrix and cut-off E-value of 0.001 (extracting is in progress...)
    * location: /home/sukaew/CAFA3/deltablast_result/ 
        * The files are in XML format. (Farrokh's code for BLASTP data should possibly work for deltaBLAST too.)

* InterproScan data (extracting is in progress...)
    * location: /home/sukaew/CAFA3/interproscan_result/

* string DB data (preparing the data is in progress...)
