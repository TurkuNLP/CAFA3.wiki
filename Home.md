Welcome to the CAFA3 wiki!

### Data
* N-terminal acetylation on Eukaryotes [NetAcet](http://www.cbs.dtu.dk/services/NetAcet/)
    * location for training: /home/sukaew/CAFA3/NetAcet/Swissprot_sequence_NetAcet_extract.tsv.gz
    * location for CAFA targets: /home/sukaew/CAFA3/NetAcet/CAFA3_sequence_NetAcet_extract.tsv.gz
        * This prediction is limited to only eukaryotic sequence with the length ranging from 40-4000 amino acids and contain Ala, Gly, Ser or Thr at positions 1-3.

* BLAST based on CAFA2 parameters setting
    * location for training: /home/sukaew/CAFA3/CAFA2/CAFA3_features/
    * location for CAFA targets: /home/sukaew/CAFA3/CAFA2/training_features/
        * default parameters for BLOSUM62
        * different from CAFA2 submission in terms of DB usage (our Swissprot training data instead of NR database), and not limit to top 50 matched sequences.

* Ensembl and Ensembl Genomes homology relationship
    * location: /home/sukaew/CAFA3/Ensembl_Egenomes/
    * CAFA targets: cafa_egenomes_homology_protein.tsv.gz, cafa_ensembl_homology_protein.tsv.gz
    * training data: training_egenomes_homology_protein.tsv.gz, training_ensembl_homology_protein.tsv.gz
        * Homology relationship comes from Ensembl and Ensembl Genomes databases. GO-ontology transfer of functions from BLAST result based on BLAST result should be determined by the type of homology between two sequences. 
        * Types: ortholog_one2one, ortholog_one2many, ortholog_many2many, within_species_paralog, other_paralog, gene_split, between_species_paralog, alt_allele, homoeolog_one2one, homoeolog_one2many, homoeolog_many2many

* [nucPred](http://www.sbc.su.se/~maccallr/nucpred/) 
    * location for CAFA targets: /home/sukaew/CAFA3/nucPred/CAFA3_nucPred.tsv.gz
    * location for training data: /home/sukaew/CAFA3/nucPred/training_nucPred.tsv.gz
        * Proteins with longer than 4,000 amino acid sequence do not have prediction. 

* [GPI anchoring](http://gpcr2.biocomp.unibo.it/gpipe/pred)
    * location for CAFA3 targets: /home/sukaew/CAFA3/predGPI/CAFA3_predGPI.tsv.gz
    * location for training data: /home/sukaew/CAFA3/predGPI/training_predGPI.tsv.gz
        * There is only one file containing the data. The model requires sequences with at least 40 amino acids long so the result does not contain the short sequences.

* [FunTaxis] (http://www.medcomp.medicina.unipd.it/funtaxis/)
    * location for CAFA targets: /home/sukaew/CAFA3/FunTaxIS/CAFA3_FunTaxIS.tsv.gz
    * location for training: /home/sukaew/CAFA3/FunTaxIS/training_FunTaxIS.tsv.gz
    * location for mapping CAFA targets: /home/sukaew/CAFA3/FunTaxIS/map_cafa2target_organism.tsv.gz
    * location for mapping training: /home/sukaew/CAFA3/FunTaxIS/map_training_organism.tsv.gz
        * Each row contains 1.) Taxonomy_id, 2.) number of experimental proteins, 3.) score determining whether the GO-id should be annotated for this organism in range of -1.0 to 1.0. The more positive, the more confidence that protein in that organism can be annotated with that particular GO-id. "None" score value refers to "dubious", whether the organism should contain this GO-id. 4.) corresponding GO-id
        * what you need to do is to link the mapping file which contains uniprotkb-id and ncbitax_id to the Funtaxis file which contain the information stated above.  
        * Unfortunately, there are organisms that do not have information on the sets of allowed GO:id, mostly viruses. And each organism can have different sets of allowed GO:id depending on their parent taxonomy.

* Taxonomy information
    * location: /home/sukaew/CAFA3/aaindex/Taxonomy/
        * the whole lineage of both training and target organisms

* GO database: [GO schema] (http://www.geneontology.org/page/lead-database-schema)
    * You can access the database using password for EVEX database on EVEX machine.  

* AAindex data
    * location: /home/sukaew/CAFA3/aaindex/aaindex_table.csv.
        * The first row is the amino acid and the first column of each row is the index accession number.

* Training data, extracted from Swissprot DB. Following our work on CAFA2, we only consider these 'EXP', 'IDA', 'IPI', 'IMP', 'IGI', 'IEP', 'TAS', 'IC' [evidence codes](http://geneontology.org/page/guide-go-evidence-codes).
    * location: /home/sukaew/CAFA3/Swiss_Prot/Swissprot_sequence.tsv.gz 
        * This file contains only the id and the sequence
    * location: /home/sukaew/CAFA3/Swiss_Prot/Swissprot_evidence.tsv.gz 
        * This file contains the GO_id and GO-evidence type for each proteins.

* BLASTP data, blasted against Swissprot DB using BLOSUM45 matrix and cut-off E-value of 0.001 (Note: most likely you do not need this data.)
    * location for CAFA targets: /home/sukaew/CAFA3/blastp_result/ 
    * location for training data: /home/sukaew/CAFA3/temp_blastp_result/ 
        * The files are in XML format.

* BLASTP features data, the extracts of XML original BLASTP results by Farrokh script 
    * location for CAFA targets: /home/sukaew/CAFA3/blastp_result_features/ 
    * location for training data: /home/sukaew/CAFA3/temp_blastp_result_features/ 
        * The files are in GZIP-tsv format. 
        
* deltaBLAST data, blasted against CDD_delta DB using BLOSUM62 matrix and cut-off E-value of 0.001
    * location for original xml format: /home/sukaew/CAFA3/deltablast_result/ 
        * The files are in XML format.

* deltaBLAST features data, the extracts of XML original deltaBLAST results by Farrokh script 
    * location for CAFA targets: /home/sukaew/CAFA3/deltablast_result_features/ 
    * location for training data: /home/sukaew/CAFA3/deltablast_result_features/ 
        * The format is the same as blastp features but instead of uniprotein-id, we have CDD:id instead. Unfortunately there is no exact mapping to GO:id for each CDD:id.

* InterproScan data (Note: Most likely you do not need to use this data.)
    * location for CAFA targets: /home/sukaew/CAFA3/interproscan_result/
    * location for training data: /home/sukaew/CAFA3/temp_interproscan_result/
        * The files are in XML format. This is the raw result from interproscan.) 

* InterproScan features data [interproscan](http://www.ebi.ac.uk/Tools/pfa/iprscan/)
    * location for CAFA targets: /home/sukaew/CAFA3/interproscan_result_features/
    * location for training data: /home/sukaew/CAFA3/temp_interproscan_result_features/
        * There are two files, "*_noGO*" and "_GO*" with slightly different information. Some of the domains might be listed twice if there are multiple GO links. E-value, score and the locations are reported in both files. If some proteins contain no pattern/domains/etc...it might be missing from the file list completely.
        * "*_noGO*" contains all signatures and the entry for each of the analysis. This files do not contain links to GO:id.
        * "*_GO*" contains only the domain with GO:id (from GO_db, metacyc, KEGG, etc.)

* string DB data (almost done ...)
    * location: /home/sukaew/CAFA3/STRING_db_extract/
        * Most target organisms are in STRING database. A few are not included but we will use the data from closely related organisms to represent the gene/protein association network. Suwisa extracted for all organisms included in STRING database except the ones we need to infer the associations. 
        * The identifiers are uniprotkb-id and one of the protein-pair is either or both in train or test data sets.

