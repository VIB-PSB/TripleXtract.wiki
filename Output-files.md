# Description of output files

Species for export must be chosen from the supported set of species. The [example file](https://github.com/VIB-PSB/TripleXtract/blob/main/data/export/input/species_to_export.tsv) lists all supported species; uncomment the lines corresponding to the species to be exported.

TripleXtract generates four output files:
- **triples** in [GAF](http://geneontology.org/docs/go-annotation-file-gaf-format-2.1/) format (see below)
- **triple evidences**: one record per document supporting each triple, including maximum score and evidence count within that document
- **MINI-EX prior**: input file for [MINI-EX](https://github.com/VIB-PSB/MINI-EX)
- **MINI-EX prior (propagated)**: MINI-EX prior with parental terms propagated

The triples file aggregates all selected species and follows the GAF 2.1 specification:

| column                    | value                               |
| ------------------------- | ---------------------------------- |
| db                        | "TripleXtract"                     |
| db_object_id              | gene id in TripleExtract           |
| db_object_symbol          | gene name from PLAZA               |
| qualifier                 | "contributes_to"                   |
| go_id                     | trait id                           |
| db_reference              | PMID                               |
| evidence_code             | "TAS"                              |
| with_or_from              |                                    |
| aspect                    | "P"                                |
| db_object_name            | gene name from PLAZA               |
| db_object_synonym         | gene synonyms                      |
| db_object_type            | "protein"                          |
| taxon                     | NCBI tax id                        |
| date                      | current date                       |
| assigned_by               | "TripleXtract"                     | 
| annotation_extension      |                                    |
| gene_product_form_id      |                                    |