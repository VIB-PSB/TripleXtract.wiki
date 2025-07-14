# Pipeline execution order

Prior to pipeline execution, the following prerequisites must be met:

- a MySQL database created using [the provided schema](https://github.com/VIB-PSB/TripleXtract/blob/main/data/database/db_schema.sql)
- database credentials included in the [configuration file](https://github.com/VIB-PSB/TripleXtract/wiki/Configuration-file)
- when orthology transfer is required, the path to the [BLAST binaries](https://blast.ncbi.nlm.nih.gov/doc/blast-help/downloadblastdata.html#downloadblastdata) specified

All steps enabled in the [configuration file](https://github.com/VIB-PSB/TripleXtract/wiki/Configuration-file) (_i.e._, options set to `yes`) will execute in sequence. Enabling every option runs the full pipeline; enabling only a subset enforces the following order:

1. metadata collection (species, gene and trait identifiers; PLAZA orthology data)  
2. extraction of species–gene–trait triples via text mining  
3. export of the collected triples  

# Metadata collection

This step gathers all metadata and is executed only once. Enable the following options in the configuration file:

- `[species]: import_to_db`
- `[genes]: import_to_db`
- `[trait_ontology]: import_to_db`
- `[gene_ontology]: import_to_db`
- `[phenotype_trait_ontology]: import_to_db`
- `[gene2accession]: import_to_db`
- (optional, for orthology transfer):
  - `[plaza]: import_plaza_synonyms`
  - `[plaza]: compute_links`
  - `[plaza]: import_orthology`


# Extraction of species–gene–trait triples via text mining

1. Download and extract the 10 [PubTator3 BioCXML](https://ftp.ncbi.nlm.nih.gov/pub/lu/PubTator3/) files into a single directory.  
2. Use a filename pattern (`XXXXX.BioC.XML`) to reference all files without listing each one individually:  
   ```cfg
   [pubtator]
   import_to_db      = yes
   file_name_pattern = /path/to/BioCXML/XXXXX.BioC.XML
   start_doc_idx     = 1    # index of first file to import
   end_doc_idx       = 200  # index of last file to import
   ```

For parallel execution, launch separate jobs with different `start_doc_idx` and `end_doc_idx` values. To process all files in one run, set `start_doc_idx` = 0 and `end_doc_idx` to the total number of BioCXML files.


# Export of the collected triples

Once text-mining completes:

- statistics can be generated using options under the `[stats]` section of the [configuration file](https://github.com/VIB-PSB/TripleXtract/wiki/Configuration-file)
- triples can be filtered and exported via the `[export]` section