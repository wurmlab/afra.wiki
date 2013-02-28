JBrowse/WebApollo depends on AnnotationEditorService (AES) for editing annotations.

**Contract**

API contract that AES should fulfill based on WebApollo release 21st December, 2012.

* get_features
* set_exon_boundaries
* add_exon
* add_transcript
* delete_feature
* merge_exons
* merge_transcripts
* split_exon
* split_transcript
* make_intron
* set_translation_start
* flipStrand
* set_longest_orf
* get_comments
* add_comments
* delete_comments
* update_comments
* get_canned_comments
* get_non_primary_dbxrefs
* add_non_primary_dbxrefs
* delete_non_primary_dbxrefs
* update_non_primary_dbxrefs
* undo
* redo
* get_history_for_features
* get_info
* get_sequence
* get_data_adapters
* get_user_permission