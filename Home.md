LTS Vitro Pilot Profiles (In progress)
--------------------------------------

We may decide to not include all the following information, or to include it as is. These profiles are primarily generated from analysis of the data and metadata we wish to move into this system from legacy datasets.

## Namespaces Used (so far)

 - foaf
 - madsrdf
 - schema
 - dcterms
 - event

### foaf:Person // madsrdf:Authority

#### RWO/Entity - Descriptive: foaf:Person, schema:Person

| Field                  | Namespace Term         | Range                         |
| ---------------------- | ---------------------- | ----------------------------- |
| Affiliation            | schema:affiliation     | schema:Organization           |
| Alternate Name         | schema:alternateName   | Literal                       |
| Biography              | dcterms:description*   | Literal                       |
| Birth Date             | schema:birthDate       | schema:Date                   |
| Countries of Residence | foaf:basedNear*        | foaf:SpatialThing             |
| Dates Active           | dct:date               |                               |
| Death Date             | schema:deathDate       | schema:Date                   |
| First Name             | schema:givenName       | literal                       |
| Gender                 | schema:gender          | schema:Male/Female or literal |
| Genre Specialization   | foaf:topic_interest    | OWL:Thing, I believe          |
| Has Authority          | madsrdf:isIdentifiedByAuthority | madsrdf:Authority    |
| Last Name              | schema:familyName      | literal                       |
| Middle Name            | ??                     |                               |
| Nationality            | schema:nationality     | schema:Country                |
| Nickname               | alt name?              |                               |
| Places of Activity     | ??                     |                               |
| Place of Birth         | schema:birthPlace      | schema:Place                  |
| Place of Death         | schema:deathPlace      | schema:Place                  |
| Preferred Biography    | ??                     |                               |
| Preferred Gender       | ??                     |                               |
| Preferred Name         | foaf:name              | Literal                       |
| Preferred Nationality  | ??                     |                               |
| Preferred Role         | ??                     |                               |
| Role                   | ??                     |                               |

#### madsrdf:Authority < skos:Concept - Descriptive, Administrative

| Field                      | Namespace Term                      | Range                      |
| -------------------------- | ----------------------------------- | -------------------------- |
| Authority Source Note      | mads:hasSource                      | mads:Source                |
| ArtStor Display Text       |                                     |                            |
| ArtStor Heading            |                                     |                            |
| Bibliography               |                                     |                            |
| Bibliography URL           |                                     |                            |
| Created On                 |                                     |                            |
| Editorial Approval         |                                     |                            |
| Identifies RWO             | madsrdf:identifiesRWO < foaf:focus  | madsrdf:RWO                |
| Migrated Record Approved   |                                     |                            |
| Modified On                |                                     |                            |
| Pref [Auth Source] Heading | madsrdf:authoritativeLabel          | string                     |
| PA Content Approval        |                                     |                            |
| Scope Note                 |                                     |                            |
| SharedShelf Concept ID     |                                     |                            |
| SharedShelf Legacy ID      | dct:identifier                      |                            |
| Source                     | dct:source                          | literal for auth datastore |

### foaf:Organization, foaf:Group, schema:PerformingGroup / mads:Authority

#### Descriptive - Entities: foaf:Organization, foaf:Group, or schema:PerformingGroup

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName | string              |
| Associated Groups     | foaf:knows           | foaf:Agent          |
| Associated Style      |                      |                     |
| Biography             | dcterms:description* | string              |
| Genre Specialization  | foaf:topic_interest  | skos:Concept        |
| Located at            | foaf:basedNear*      |                     |
| Nationality           | schema:nationality   |                     |
| Nickname              |                      |                     |
| Date created          |                      |                     |
| Date dissolved        |                      |                     |
| Preferred Biography   |                      |                     |
| Preferred Gender      |                      |                     |
| Preferred Name        |                      |                     |
| Preferred Nationality |                      |                     |
| Preferred Role        |                      |                     |
| Role                  |                      |                     |
| Type                  |                      |                     |

#### madsrdf:Authority < skos:Concept - Descriptive, Administrative

| Field                      | Namespace Term                      | Range                      |
| -------------------------- | ----------------------------------- | -------------------------- |
| Authority Source Note      | mads:hasSource                      | mads:Source                |
| ArtStor Display Text       |                                     |                            |
| ArtStor Heading            |                                     |                            |
| Bibliography               |                                     |                            |
| Bibliography URL           |                                     |                            |
| Created On                 |                                     |                            |
| Editorial Approval         |                                     |                            |
| Identifies RWO             | madsrdf:identifiesRWO < foaf:focus  | madsrdf:RWO                |
| Migrated Record Approved   |                                     |                            |
| Modified On                |                                     |                            |
| Pref [Auth Source] Heading | madsrdf:authoritativeLabel          | string                     |
| PA Content Approval        |                                     |                            |
| Scope Note                 |                                     |                            |
| SharedShelf Concept ID     |                                     |                            |
| SharedShelf Legacy ID      | dct:identifier                      |                            |
| Source                     | dct:source                          | literal for auth datastore |

### schema:Event, event:Event < Performances, Productions

#### Descriptive - Entities < event:Event, schema:Event

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Associated Groups     | event:agent          |                     |
| Associated Period     |                      |                     |
| Associated Style      |                      |                     |
| Contributors          |                      |                     |
| Culture               |                      |                     |
| Genre Specialization  |                      |                     |
| Date                  |                      |                     |
| Instrumentation       |                      |                     |
| Language              |                      |                     |
| Place                 |                      |                     |
| Performance hasParts  |                      |                     |
| Performance isPartOf  |                      |                     |
| Performed Work        |                      |                     |
| Preferred Name        |                      |                     |
| Participants / Roles  |                      |                     |
| Scope Note            |                      |                     |
| Summary               |                      |                     |
| Type                  |                      |                     |

#### madsrdf:Authority < skos:Concept - Descriptive, Administrative

| Field                      | Namespace Term                      | Range                      |
| -------------------------- | ----------------------------------- | -------------------------- |
| Authority Source Note      | mads:hasSource                      | mads:Source                |
| ArtStor Display Text       |                                     |                            |
| ArtStor Heading            |                                     |                            |
| Bibliography               |                                     |                            |
| Bibliography URL           |                                     |                            |
| Created On                 |                                     |                            |
| Editorial Approval         |                                     |                            |
| Identifies RWO             | madsrdf:identifiesRWO < foaf:focus  | madsrdf:RWO                |
| Migrated Record Approved   |                                     |                            |
| Modified On                |                                     |                            |
| Pref [Auth Source] Heading | madsrdf:authoritativeLabel          | string                     |
| PA Content Approval        |                                     |                            |
| Scope Note                 |                                     |                            |
| SharedShelf Concept ID     |                                     |                            |
| SharedShelf Legacy ID      | dct:identifier                      |                            |
| Source                     | dct:source                          | literal for auth datastore |

### Places / Geographic

#### Descriptive - Entities

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Associated Groups     |                      |                     |
| Associated Period     |                      |                     |
| Associated Style      |                      |                     |
| Contributors          |                      |                     |
| Culture               |                      |                     |
| Genre Specialization  |                      |                     |
| Date                  |                      |                     |
| Instrumentation       |                      |                     |
| Language              |                      |                     |
| Place                 |                      |                     |
| Performance hasParts  |                      |                     |
| Performance isPartOf  |                      |                     |
| Performed Work        |                      |                     |
| Preferred Name        |                      |                     |
| Participants / Roles  |                      |                     |
| Scope Note            |                      |                     |
| Summary               |                      |                     |
| Type                  |                      |                     |

#### Descriptive & Administrative - Authorities / Concepts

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

### Concepts

#### Descriptive - Entities

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Associated Groups     |                      |                     |
| Associated Period     |                      |                     |
| Associated Style      |                      |                     |
| Contributors          |                      |                     |
| Culture               |                      |                     |
| Genre Specialization  |                      |                     |
| Date                  |                      |                     |
| Instrumentation       |                      |                     |
| Language              |                      |                     |
| Place                 |                      |                     |
| Performance hasParts  |                      |                     |
| Performance isPartOf  |                      |                     |
| Performed Work        |                      |                     |
| Preferred Name        |                      |                     |
| Participants / Roles  |                      |                     |
| Scope Note            |                      |                     |
| Summary               |                      |                     |
| Type                  |                      |                     |

#### Descriptive & Administrative - Authorities / Concepts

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