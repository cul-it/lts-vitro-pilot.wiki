GloPAD Authorities / Entities
-----------------------------

Contains entity types including:

- Agents: Persons, Organizations (primarily performing art groups)
- Events: Performances, Productions
- Places: Presumed Geographical and/or Administrative

Others related to Works (digital and intellectual) to be modeled, stored in repository system. Uncertain about art works, genres/formats, temporal until can get access to the database.

Descriptive - Agent Entities
----------------------------

### Agent: Performing Arts Group

- Date created, Date dissolved / Coverage.temporal: DC, The extent or scope of the content of the resource. With the temporal attribute, this means a temporal period label, date, or date range.
- **Preferred Name** : d_person / d_person_group (confirm usage) : PA Group Name, PA Group Alternate Name, PA Group Associated Person(s) / Creator: DC, An entity primarily responsible for making the content of the resource. Examples of a Creator include a person, an organization, or a service.
- **Role** : d_role (various Event roles for agents): Associated Person Function / Creator.Role: VRA, The names, appellations, or other identifiers assigned to an individual, group, corporate body, or other entity that has contributed to the design, creation, production, manufacture, or alteration of the work or image.
- Date Created / Date.Beginning: VRA, [Beginning of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- Date Dissolved / Date.Completion: VRA, [End of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- PA Group Alternate Name Type / Related Works-Relationship Type: CDWA, The kind of relationship between the work being described and another work.
- PA Group {isPartOf} Associated Institution(s), Associated PA Group(s) / Relation.isPartOf: DC, The described resource is a physical or logical part of the referenced resource.
- Bibliographic References / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- PA Group {references} Page Numbers Referenced / Relation.references: DC, The described resource references, cites, or otherwise points to the referenced resource.
- Associated Movement(s) / Style/Period.Movement: VRA, A defined style, historical period, group, school, dynasty, movement, etc. whose characteristics are represented in the Work or Image.
- Associated PA Type/Name / Subject: DC, The topic of the content of the resource. Typically, a Subject will be expressed as keywords, key phrases or classification codes that describe a topic of the resource. Recommended best practice is to select a value from a controlled vocabulary or formal classification scheme.
- Person entering data / Cataloging History - Cataloger Name : CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date : Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- Notes

### Agent: Person

- **Place of Death / Place of Birth**: Birth Date, Death Date / Coverage.temporal: DC, The extent or scope of the content of the resource. With the temporal attribute, this means a temporal period label, date, or date range.
- Person Primary Name / Creator: DC, An entity primarily responsible for making the content of the resource. Examples of a Creator include a person, an organization, or a service.
- **Death Date / Birth Date**: Birth Date (exact), Death Date (exact)  / Creator Identification – Birth Date Creator Identification – Death Date: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- Dates Active / Creator Identification – Earliest Active Date Creator Identification – Latest Active Date: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- **Gender** : Gender / Creator Identification – Gender: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- **Role** : d_role (various Event roles for agents): Genre Specialization / Creator Identification – Life Roles: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- **Nationality**: Country / Creator Identification – Nationality/Citizenship: CDWA, An indication of the country or nation-state where the individual was born or of which he or she is a citizen or member, or in which a corporate body operated. Nationality and citizenship should be broadly interpreted; this is not a legalistic definition.
- **Geographic Affiliations** : Geographic Affiliations / Creator Identification – Places of Activity: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- Alternate Name / Creator Identification – Variant Names: CDWA, Information about artists, architects, and other individuals and corporate bodies responsible for the design and production of works of art and architecture. This authority may also be used to store information about patrons and other people or corporate bodies important to the record for the work.
- Cultural Identity / Culture: VRA, The name of the culture, people (ethnonym), or adjectival form of a country name from which a Work or Image originates or with which the Work or Image has been associated.
- **Alternate Name(s)** : d_person_altname, d_person_altnametype : Person Alternate Name Type / Related Works-Relationship Type: CDWA, The kind of relationship between the work being described and another work.
- **Affiliation** : d_person_affiliation (how differ from role?) : Person {isPartOf} PA Group Affiliations, Institutional Affiliations / Relation.isPartOf: DC, The described resource is a physical or logical part of the referenced resource.
- Bibliographic References / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- **Preferred Name** : d_person : Person Primary Name Source / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- Person {references} Page Numbers Referenced / Relation.references: DC, The described resource references, cites, or otherwise points to the referenced resource.
- Person entering data / Cataloging History - Cataloger Name : CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date : Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- **Notes**: Notes
-

### Database table fields not mapped to above?

- **Preferred Role** :
- **Biographical Note** :
- **Country/ies of Residence**
- **Genre specialization**
- **Performing Art Group Affiliations**
- **Located at** : d_person_geographic_affiliation
- **??** : d_person_russian
- Person Character:
- personID
- functionID
- instrumentID
- roleID
- characterID
- createDateID
- dissolveDateID
- placeID
- namenotes
- lastUpdatedByID
- lastUpdatedDateID
- editorialApprovalID
- PAContentApprovalID
- migrationApprovalID

Descriptive - Event Entities
----------------------------

### Work/Event - Performance

- Performance Place / Coverage.spatial: DC, The extent or scope of the content of the resource. With the spatial attribute, this means the spatial location (a place name or geographic coordinates).
- Performance Date / Coverage.temporal: DC, The extent or scope of the content of the resource. With the temporal attribute, this means a temporal period label, date, or date range.
- Performance Person / Creator: DC, An entity primarily responsible for making the content of the resource. Examples of a Creator include a person, an organization, or a service.
- Performance Person Function (subdivided into Instrument, Performing Role, Character Name) / Creator.Role: VRA, The names, appellations, or other identifiers assigned to an individual, group, corporate body, or other entity that has contributed to the design, creation, production, manufacture, or alteration of the work or image.
- Performance Date / Date [Used for performances/activities; Date.created used for Objects]: DC, A date associated with an event in the life cycle of the resource.
- Performance Language(s) / Language: DC, A language of the intellectual content of the resource. Recommended best practice is to use RFC 3066, which, in conjunction with ISO 639, defines two- and three-letter primary language tags with optional subtags.
- Performance {hasPart} Performance Section, Performance Section of Piece / Relation.hasPart: DC, The described resource includes the referenced resource either physically or logically.
- Performance {isPartOf} Performance Production / Relation.isPartOf: DC, The described resource is a physical or logical part of the referenced resource.
- Performance {isVersionOf} Performance Piece / Relation.isVersionOf: DC, The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.
- Character Type
- Person entering data / Cataloging History - Cataloger Name : CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date : Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- Notes

### Event? Production

- Production Location(s) / Coverage.spatial: DC, The extent or scope of the content of the resource. With the spatial attribute, this means the spatial location (a place name or geographic coordinates).
- Beginning Date, End Date / Coverage.temporal: DC, The extent or scope of the content of the resource. With the temporal attribute, this means a temporal period label, date, or date range.
- PA Group(s) in Production, Production Person Component: Component Associated Person / Creator: DC, An entity primarily responsible for making the content of the resource. Examples of a Creator include a person, an organization, or a service.
- Production Person Function (subdivided into Instrument, Performing Role, Character Name) / Creator.Role: VRA, The names, appellations, or other identifiers assigned to an individual, group, corporate body, or other entity that has contributed to the design, creation, production, manufacture, or alteration of the work or image.
- Beginning Date / Date.Beginning: VRA, [Beginning of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- End Date / Date.Completion: VRA, [End of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- Production Elements / Description.abstract: DC, A summary of the content of the resource.
- Production Alternate Name Type; Type(s) of Production / Related Works-Relationship Type: CDWA, The kind of relationship between the work being described and another work.
- Bibliographic References / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- Production {isVersionOf} Associated Production(s) / Relation.isVersionOf: DC, The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.
- Production {references} Page Numbers Referenced / Relation.references: DC, The described resource references, cites, or otherwise points to the referenced resource.
- Performing Art Type, Production Arts of Performance / Subject: DC, The topic of the content of the resource. Typically, a Subject will be expressed as keywords, key phrases or classification codes that describe a topic of the resource. Recommended best practice is to select a value from a controlled vocabulary or formal classification scheme.
- Production Name, Production Piece(s) / Title: DC, A name given to the resource. Typically, a Title will be a name by which the resource is formally known.
- Production Alternate Name / Title.alternative: DC, Any form of the title used as a substitute or alternative to the formal title of the resource. This qualifier can include Title abbreviations as well as translations.
- Character Type
- Person entering data / Cataloging History - Cataloger Name: CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date: Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- Notes

###?? : Performing Arts

- Associated Geographical Region PA Group: PA Group Location(s) / Coverage.spatial: DC, The extent or scope of the content of the resource. With the spatial attribute, this means the spatial location (a place name or geographic coordinates).
- Cultural Identity / Culture: VRA, The name of the culture, people (ethnonym), or adjectival form of a country name from which a Work or Image originates or with which the Work or Image has been associated.
- PA Alternate Name Type / Related Works-Relationship Type: CDWA, The kind of relationship between the work being described and another work.
- Performing Arts {hasPart} Associated PA Group(s) / Relation.hasPart: DC, The described resource includes the referenced resource either physically or logically.
- PA: Associated Historical Period / Style/Period.Period: VRA, A defined style, historical period, group, school, dynasty, movement, etc. whose characteristics are represented in the Work or Image.
- PA General Genre/Type, Arts of Performance / Subject: DC, The topic of the content of the resource. Typically, a Subject will be expressed as keywords, key phrases or classification codes that describe a topic of the resource. Recommended best practice is to select a value from a controlled vocabulary or formal classification scheme.
- PA Name / Title: DC, A name given to the resource. Typically, a Title will be a name by which the resource is formally known.
- PA Alternate Name / Title.alternative: DC, Any form of the title used as a substitute or alternative to the formal title of the resource. This qualifier can include Title abbreviations as well as translations.
- Performing Arts: Is this PA performed contemporarily?
- PA Performing Roles
- PA Instrumentation
- Person entering data / Cataloging History - Cataloger Name : CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date : Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- Notes

### Database table fields?

- d_performance
- d_instrument
- d_instrumentation
- d_associated_movement
- d_pa_group
- d_pa_group_altname
- d_pa_altname
- d_pa_altnametype
- d_pa_geographic_affiliation
- d_pa_group_altnametype
- d_performing_arts
  - name
  - contemporaryFlag
  - culturalIdentity
  - notes
  - lastUpdatedByID
  - lastUpdatedDateID
  - editorialApprovalID
  - PAContentApprovalID
  - migrationApprovalID
- d_production
  - startDateID
  - endDateID
  - name
  - element
  - notes
  - lastUpdatedByID
  - lastUpdatedDateID
  - editorialApprovalID
  - PAContentApprovalID
  - migrationApprovalID
  - d_production_type
  - d_production_altname
  - d_production_altname_type
  - d_production_artsofperformance
- d_date
- d_role
- d_character
- d_character_type

Descriptive - Place Entities
----------------------------

### Place (Geo / Admin)

- Primary Name / Coverage.spatial: DC, The extent or scope of the content of the resource. With the spatial attribute, this means the spatial location (a place name or geographic coordinates).
- Open/Creation Date, Close/Destroyed Date / Coverage.temporal: DC, The extent or scope of the content of the resource. With the temporal attribute, this means a temporal period label, date, or date range.
- Open/Creation Date / Date.Beginning: VRA, [Beginning of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- Close/Destroyed Date / Date.Completion: VRA, [End of] range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.
- Place URL / Identifier: DC, An unambiguous reference to the resource within a given context.
- Country, Postal Code, Province/State, City, Address / Place/Location Identification-Coordinates: CDWA, Information about geographic places important to the work of art, architecture, or to the creators. This authority includes administrative entities, such as nations or cities, and physical features, such as rivers or continents.
- Place Type / Place/Location Identification-Place Types: CDWA, Information about geographic places important to the work of art, architecture, or to the creators. This authority includes administrative entities, such as nations or cities, and physical features, such as rivers or continents.
- Place Alternate Name / Place/Location Identification-Variant Place Names: CDWA, Information about geographic places important to the work of art, architecture, or to the creators. This authority includes administrative entities, such as nations or cities, and physical features, such as rivers or continents.
- Place {isPartOf} Place/Institutional Affiliation / Relation.isPartOf: DC, The described resource is a physical or logical part of the referenced resource.
- Place Primary Name Source / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- Bibliographic References / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- Place {references} Page Numbers Referenced / Relation.references: DC, The described resource references, cites, or otherwise points to the referenced resource.
- Character Type
- Person entering data / Cataloging History - Cataloger Name: CDWA, Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Date entered / Cataloging History – Date: Documentation of the creation and modification of the description of a work, including who made the description and when, along with any relevant notes. This category also describes any subsequent revisions made by the author or any other person.
- Administrative fields: Editorial Approval, PA Content Approval, Migrated Record Approved
- Notes

### Database fields?

- d_place
- d_place_altname
- d_place_altnametype
- d_place_affiliation
- d_place_type

Descriptive & Administrative - Authorities / Concepts
-----------------------------------------------------

- **ArtStor Display Text** :
- **SharedShelf Concept ID** :
- **SharedShelf Legacy ID** :
- **ArtStor Heading** :
- **Preferred ArtStor Heading** :
- **Authority Source Note** :
- **Created On** :
- **Modified On** :
- **Source** : "GloPAD"

GloPAD Datastore
================

### Fields:

Waiting for access to MongoDB (I think it was MongoDB database) to analyze. Following is based on [GloPAD Migration documentation](https://github.com/cul-it/glopad-migration).

### Biographical Reference

- d_bibliography
- d_biblio_author
- d_biblio_authortype
- d_biblio_identifier_type
- d_biblio_type_of_manuscript
- d_biblio_type_of_work
- d_biblio_correspondence
- d_biblio_emedium
- d_biblio_persontype

### Performance

- d_performance
- d_instrument
- d_instrumentation
- d_associated_movement

### Performing Art

- d_performing_arts
- d_pa_group
- d_pa_group_altname
- d_pa_altname
- d_pa_geographic_affiliation
- d_pa_group_altnametype
- d_pa_altnametype

### Performing Art Group

### Person

- d_person
- d_person_altname
- d_piece_altname
- d_person_geographic_affiliation
- d_person_russian
- d_person_affiliation
- d_person_group
- d_person_altnametype

### Piece

- d_piece
- d_piece_altname
- d_piece_affiliation
- d_piece_altnametype
- d_piece_altname_type
- d_piece_relation_type

### Place

- d_place
- d_place_altname
- d_place_altnametype
- d_place_affiliation
- d_place_type

### Production

- d_production
- d_production_altname
- d_production_artsofperformance
- d_production_altname_type
- d_production_type

### Source Object

- d_source_object

### Other (Work, Structural TBD)

- d_date
- d_era
- d_month
- d_period
- d_century
- d_role
- d_character
- d_character_type
- d_culture
- d_country
- d_function
- d_category
- d_arts_of_performance
- d_altname_type
- d_authority
- d_sound_field
- d_color_palette
- d_part_of_body
- d_language
- d_component
- d_component_type
- d_component_geographic_affiliation
- d_format
- d_formatsubcategory
- d_formatcategory
- d_named_genre
- d_structure_division
- d_digdoc
- d_collection
- d_series
- d_credit_line
- d_section
- d_ordering_info
- d_mime_type
- d_size_measure
- d_frame_rate
- d_user_preference
- d_institution
- d_repository
