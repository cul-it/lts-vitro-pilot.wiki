LTS Vitro Pilot Profiles
------------------------

We may decide to not include all the following information, or to include it as is. These profiles are primarily generated from analysis of the data and metadata we wish to move into this system from legacy datasets.

### schema:Person, foaf:Person // madsrdf:Authority

#### RWO/Entity - Descriptive

| Field                  | Namespace Term         | Range               |
| ---------------------- | ---------------------- | ------------------- |
| Affiliation            | madsrdf:hasAffiliation | madsrdf:Affiliation |
| Alternate Name         | schema:alternateName   | Literal             |
| Biography              |                        |                     |
| Birth Date             | schema:birthDate       | schema:Date         |
| Countries of Residence |                        |                     |
| Dates Active           |                        |                     |
| Death Date             | schema:deathDate       | schema:Date         |
| First Name             | schema:givenName       | literal             |
| Gender                 | schema:gender          | schema:Male/Female or literal|
| Genre Specialization   |                        |                     |
| Geographic Affiliation |                        |                     |
| Last Name              | schema:familyName      | literal             |
| Middle Name            |                        |                     |
| Nationality            | schema:nationality     | schema:Country      |
| Nickname               |                        |                     |
| Places of Activity     |                        |                     |
| Place of Birth         | schema:birthPlace      | schema:Place        |
| Place of Death         | schema:deathPlace      | schema:Place        |
| Preferred Biography    |                        |                     |
| Preferred Gender       |                        |                     |
| Preferred Name         |                        |                     |
| Preferred Nationality  |                        |                     |
| Preferred Role         |                        |                     |
| Role                   |                        |                     |
| Scope Note             |                        |                     |

#### madsrdf:Authority, skos:Concept - Descriptive, Administrative

| Field                     | Namespace Term  | Range               |
| ------------------------- | --------------- | ------------------- |
| Authority Source Note     |                 |                     |
| ArtStor Display Text      |                 |                     |
| ArtStor Heading           |                 |                     |
| Bibliography              |                 |                     |
| Bibliography URL          |                 |                     |
| Created On                |                 |                     |
| Editorial Approval        |                 |                     |
| Migrated Record Approved  |                 |                     |
| Modified On               |                 |                     |
| Preferred ArtStor Heading |                 |                     |
| PA Content Approval       |                 |                     |
| SharedShelf Concept ID    |                 |                     |
| SharedShelf Legacy ID     |                 |                     |
| Source                    | dcterms:source  | literal for auth datastore |

### foaf:Organization, foaf:Group, schema:PerformingGroup

#### Descriptive - Entities

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Associated Groups     |                      |                     |
| Associated Style      |                      |                     |
| Biography             |                      |                     |
| Genre Specialization  |                      |                     |
| Located at            |                      |                     |
| Nationality           |                      |                     |
| Nickname              |                      |                     |
| Date created          |                      |                     |
| Date dissolved        |                      |                     |
| Preferred Biography   |                      |                     |
| Preferred Gender      |                      |                     |
| Preferred Name        |                      |                     |
| Preferred Nationality |                      |                     |
| Preferred Role        |                      |                     |
| Role                  |                      |                     |
| Scope Note            |                      |                     |
| Type                  |                      |                     |

#### madsrdf:Authority, skos:Concept - Descriptive, Administrative

| Field                     | Namespace Term  | Range               |
| ------------------------- | --------------- | ------------------- |
| Authority Source Note     |                 |                     |
| ArtStor Display Text      |                 |                     |
| ArtStor Heading           |                 |                     |
| Bibliography              |                 |                     |
| Bibliography URL          |                 |                     |
| Created On                |                 |                     |
| Editorial Approval        |                 |                     |
| Migrated Record Approved  |                 |                     |
| Modified On               |                 |                     |
| Preferred ArtStor Heading |                 |                     |
| PA Content Approval       |                 |                     |
| SharedShelf Concept ID    |                 |                     |
| SharedShelf Legacy ID     |                 |                     |
| Source                    |                 |                     |

### schema:Event < Performances, Productions

#### Descriptive - Entities

Descriptive - Event Entities
----------------------------

| Field                 | Namespace Term  | Range               |
| --------------------- | --------------- | ------------------- |
| Alternate Name        |

### Work/Event - Performance, Production

#### Descriptive - Entities

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Associated Groups     |                      |                     |
| Associated Style      |                      |                     |
| Contributors          |                      |                     |
| Genre Specialization  |                      |                     |
| Located at            |                      |                     |
| Nationality           |                      |                     |
| Nickname              |                      |                     |
| Date                  |                      |                     |
| Language              |                      |                     |
| Place                 |                      |                     |
| Preferred Gender      |                      |                     |
| Preferred Name        |                      |                     |
| Preferred Nationality |                      |                     |
| Preferred Role        |                      |                     |
| Other Participants    |                      |                     |
| Scope Note            |                      |                     |
| Type                  |                      |                     |


- Performance {hasPart} Performance Section, Performance Section of Piece / Relation.hasPart: DC, The described resource includes the referenced resource either physically or logically.
- Performance {isPartOf} Performance Production / Relation.isPartOf: DC, The described resource is a physical or logical part of the referenced resource.
- Performance {isVersionOf} Performance Piece / Relation.isVersionOf: DC, The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.

### Event?

- PA Group(s) in Production, Production Person Component: Component Associated Person / Creator: DC, An entity primarily responsible for making the content of the resource. Examples of a Creator include a person, an organization, or a service.
- Production Person Function (subdivided into Instrument, Performing Role, Character Name) / Creator.Role: VRA, The names, appellations, or other identifiers assigned to an individual, group, corporate body, or other entity that has contributed to the design, creation, production, manufacture, or alteration of the work or image.
- Production Elements / Description.abstract: DC, A summary of the content of the resource.
- Production Alternate Name Type; Type(s) of Production / Related Works-Relationship Type: CDWA, The kind of relationship between the work being described and another work.
- Bibliographic References / Relation.isReferencedBy: DC, The described resource is referenced, cited, or otherwise pointed to by the referenced resource.
- Production {isVersionOf} Associated Production(s) / Relation.isVersionOf: DC, The described resource is a version, edition, or adaptation of the referenced resource. Changes in version imply substantive changes in content rather than differences in format.
- Production {references} Page Numbers Referenced / Relation.references: DC, The described resource references, cites, or otherwise points to the referenced resource.
- Performing Art Type, Production Arts of Performance / Subject: DC, The topic of the content of the resource. Typically, a Subject will be expressed as keywords, key phrases or classification codes that describe a topic of the resource. Recommended best practice is to select a value from a controlled vocabulary or formal classification scheme.
- Production Name, Production Piece(s) / Title: DC, A name given to the resource. Typically, a Title will be a name by which the resource is formally known.
- Production Alternate Name / Title.alternative: DC, Any form of the title used as a substitute or alternative to the formal title of the resource. This qualifier can include Title abbreviations as well as translations.
- Character Type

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


#### Descriptive & Administrative - Authorities / Concepts

-

### Places / Geographic

#### Descriptive - Entities

-

#### Descriptive & Administrative - Authorities / Concepts

-
