Phenotype Database Structure
----
  
##SQL##
```
#!python

-- Table structure for phenotype database --
-- Project: Pheneotype Database Jax Aging Project
-- Berndt Lab
-- created on: 11/30/2012

CREATE TABLE mice (
	id 						SERIAL PRIMARY KEY,
	strain_id				integer NOT NULL,
	date_born				date,
	subm_date				date,
	age						int(4),
	sex						character varying(1),
	code					character varying(4)
);

CREATE TABLE mouse_details (
	id 						SERIAL PRIMARY KEY, 
	mouse_id				integer NOT NULL, 
	necrop_yr				integer(11), 
	spec_no					integer(11), 
	scientist				character varying(30), 
	building				character varying(3), 
	room					character varying(4), 
	genotype				character varying(30), 
	numb_anim				integer(11), 
	pedigree_no				character varying(25), 
	sire_pedigree			character varying(25), 
	dam1_pedigree			character varying(25), 
	dam2_pedigree			character varying(25), 
	otherid					character varying(30), 
	clinic_no				character varying(7), 
	mating					character varying(1), 
	color_photo				integer(1), 
	bw_photo				integer(1), 
	micro_photo				integer(1), 
	frozen_tiss				integer(1), 
	histology				integer(1), 
	xray					integer(1), 
	sem						integer(1), 
	insitu					integer(1), 
	wax_block				integer(1), 
	wet_tissue				integer(1), 
	clin_path				integer(1), 
	rna						integer(1), 
	source					character varying(2), 
	category				character varying(3), 
	grossdesc				text, 
	diag_memo				text, 
	pathologis				character varying(3), 
	pre_date				date, 
	tel_date				date, 
	final_date				date, 
	dx_1					character varying(66), 
	dx_2					character varying(66), 
	dx_3					character varying(66), 
	dx_4					character varying(66), 
	dx_5					character varying(66), 
	dx_6					character varying(66), 
	dx_7					character varying(66), 
	line_num				character varying(8), 
	construct				character varying(64), 
	jr_num					integer(11)
);

CREATE TABLE strains (
	id						SERIAL PRIMARY KEY,
	name					character varying(120)
);

CREATE TABLE special_tests (
	id						SERIAL PRIMARY KEY, 
	mouse_id				integer NOT NULL, 
	test_name_id			integer NOT NULL, 
	serology				character varying(5), 
	no_pos					integer(4), 
	no_neg					integer(4), 
	result					double, 
	resultunits				character varying(16), 
	charge					double, 
	desc					character varying(30), 
	testcomment				text, 
	necrop_yr				integer(11), 
	spec_no					integer(11), 
	test					character varying(8), 
	organism				character varying(4)
);

CREATE TABLE test_names (
	id						SERIAL PRIMARY KEY,
	test					character varying(8),
	testdesc				character varying(60),
	unitprice				double
);

CREATE TABLE diagnoses (
	id						SERIAL PRIMARY KEY, 
	mouse_id        		integer NOT NULL, 
	disease_desc_term_id	integer NOT NULL, 
	dxorder					float, 
	score					integer(11), 
	_necrop_yr				integer(11), 
	_spec_no				integer(11), 
	mouse_anatomy_term_id	integer NOT NULL, 
	path_base_term_id		integer NOT NULL
);

CREATE TABLE disease_desc_terms (
	id						SERIAL PRIMARY KEY, 
	disease_description		character varying(100), 
	disease_desc_code		character varying(9), 
	disease_desc			character varying(110) NOT NULL, 
	comments				text
	);

CREATE TABLE mouse_anatomy_terms (
	id 						SERIAL PRIMARY KEY, 
	term					character varying(255), 
	synonyms				character varying(100), 
	MA_term					character varying(115)
);

CREATE TABLE path_base_terms (
	id						SERIAL PRIMARY KEY, 
	term					character varying(255), 
	photo_needed			character varying(16), 
	definition				text, 
	definition_reference	text, 
	comments				text, 
	MPATH_term				charcter varying(255)
);

CREATE TABLE anat_terms (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16)
	name					character varying(128), 
	def						text, 
	tag						text, 
	comment					text, 
	created_by				character varying(64), 
	created_on				date, 
	xref					text, 
	is_obsolete				integer
);

CREATE TABLE anat_synonyms (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	name					character varying(128), 
	type					character varying(16), 
	tag						text
);

CREATE TABLE anat_alts (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	alt [term_id]			character varying(16)
);

CREATE TABLE anat_is_as (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	is_a [term_id]			character varying(16)
);

CREATE TABLE anat_relationships (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	type					character varying(16), 
	relationship [term_id]	character varying(16)
);

CREATE TABLE mpath_terms (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16),
	name					character varying(128), 
	def						text, 
	tag						text, 
	comment					text, 
	created_by				character varying(64), 
	created_on				date,		 
	xref					text, 
	is_obsolete				integer(1)
);

CREATE TABLE mpath_synonyms (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	name					character varying(128), 
	type					character varying(16), 
	tag						text
);

CREATE TABLE mpath_alts (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	alt [term_id]			character varying(16)
);

CREATE TABLE mpath_is_as (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	is_a [term_id]			character varying(16)
);

CREATE TABLE mpath_relationships (
	id						SERIAL PRIMARY KEY, 
	term_id					character varying(16), 
	type					character varying(16), 
	relationship [term_id]	character varying(16)
);

```