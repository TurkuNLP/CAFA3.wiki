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

* BLASTP data, blasted against Swissprot DB using BLOSUM45 matrix and cut-off E-value of 0.001
    * location: /home/sukaew/CAFA3/blastp_result/ 
        * The files are in XML format. (Farrokh has a code working for CAFA2 that can extract top 50 hits.)

* BLASTP features data, the extracts of XML original BLASTP results by Farrokh script (Currently, matched sequences identifiers are uniprot-acc, we will modify so the matches are identified with uniprotkb-id, instead of uniprot-acc.)
    * location: /home/sukaew/CAFA3/blastp_result_features/ 
        * The files are in GZIP-tsv format. 

* deltaBLAST data, blasted against CDD_delta DB using BLOSUM62 matrix and cut-off E-value of 0.001 (Currently, it matches CDD profile which Suwisa is not sure how to link them to GO-id yet. She will discuss with Martti and see what we can do.)
    * location: /home/sukaew/CAFA3/deltablast_result/ 
        * The files are in XML format. (Farrokh's code with minor modification for BLASTP data should possibly work for deltaBLAST too,)

* InterproScan data
    * location: /home/sukaew/CAFA3/interproscan_result/

* InterproScan features data [interproscan www](http://www.ebi.ac.uk/Tools/pfa/iprscan/)
    * location: /home/sukaew/CAFA3/interproscan_result_features/
        * Some sequences might contain a lot of domains, but I extracted only the sub-sequences that can be linked to GO-id. Sometimes, a few subsequences maybe contribute the GO-annotation. Many of analysis includes E-value as well.
        * Note: not all sequences contain the patterns analysed by interproscan's tools. So 
* string DB data (almost done ...)
    * location: /home/sukaew/CAFA3/STRING_db_extract/
        * Most target organisms are in STRING database. A few are not included but we will use the data from closely related organisms to represent the gene/protein association network. Suwisa extracted for all organisms included in STRING database except the ones we need to infer the associations. 
        * The identifiers are unprotkb-id and one of the protein-pair is either or both in train or test data sets.
        

