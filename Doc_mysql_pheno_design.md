Phenotype Database Design
----
  
## Key ##
* [[#|underlined]] fields are primary keys.
* //Italic// fields are foreign keys.
* **Bold** fields are composite keys that are both primary and foreign keys.

## Design ##
* mice ([[#|mouse_id]], //strain_id//, date_born, subm_date, age, sex, code)

* mouse_details ([[#|mouse_detail_id]], //mouse_id//, necrop_yr, spec_no, scientist, building, room, genotype, numb_anim, pedigree_no, sire_pedigree, dam1_pedigree, dam2_pedigree, otherid, clinic_no, mating, color_photo, bw_photo, micro_photo, frozen_tiss, histology, xray, sem, insitu, wax_block, wet_tissue, clin_path, rna, source, category, grossdesc, diag_memo, pathologis, pre_date, tel_date, final_date, dx_1, dx_2, dx_3, dx_4, dx_5, dx_6, dx_7, line_num, construct, jr_num)

* strains ([[#|strain_id]], name)

* special_tests ([[#|special_test_id]], //mouse_id//, //test_name_id//, serology, no_pos, no_neg, result, resultunits, charge, desc, testcomment, necrop_yr, spec_no, test, organism)

* test_names ([[#|test_name_id]], test, testdesc, unitprice)

* diagnoses ([[#|diagnosis_id]], //mouse_id//, disease_desc_term_id, dxorder, score, _necrop_yr, _spec_no, //mouse_anatomy_term_id//, //path_base_term_id//)

* disease_desc_terms ([[#|disease_desc_term_id]], disease_description, disease_desc_code, **disease_desc**, comments)

* mouse_anatomy_terms ([[#|mouse_anatomy_term_id]], term, synonyms, MA_term)

* path_base_terms ([[#|path_base_term_id]], term, photo_needed, definition, definition_reference, comments, MPATH_term)

* anat_terms ([[#|anat_term_id]], name, def, tag, comment, created_by, created_on, xref, is_obsolete)

* anat_synonyms ([[#|anat_synonym_id]], //term_id//, name, type, tag)

* anat_alts ([[#|anat_alt_id]], //term_id//, alt [term_id])

* anat_is_as ([[#|anat_is_as_id]], //term_id//, is_a [term_id])

* anat_relationships ([[#|anat_relationship_id]], //term_id, type//, relationship [term_id])

* mpath_terms ([[#|mpath_term_id]], name, def, tag, comment, created_by, created_on, xref, is_obsolete)

* mpath_synonyms ([[#|mpath_synonym_id]], //term_id//, name, type, tag)

* mpath_alts ([[#|mpath_alt_id]], //term_id//, alt [term_id])

* mpath_is_as ([[#|mpath_is_as_id]], //term_id//, is_a [term_id])

* mpath_relationships ([[#|mpath_relationship_id]], //term_id, type//, relationship [term_id])



