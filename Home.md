LTS Vitro Pilot Profiles (In progress)
--------------------------------------

We may decide to not include all the following information, or to include it as is. These profiles are primarily generated from analysis of the data and metadata we wish to move into this system from legacy datasets.

## Namespaces Used (so far)

 - foaf
 - madsrdf
 - schema
 - dcterms
 - event
 - edm
 - vs
 - wgs84_pos

## Agents

### foaf:Agent < schema:Thing, madsrdf:RWO (entailed)

| Field                  | Namespace Term         | Range                         |
| ---------------------- | ---------------------- | ----------------------------- |
| Label                  | rdfs:label             | Literal                       |
| Preferred Name         | foaf:name              | Literal                       |
| Alternate Name         | skos:altLabel          | Literal             |
| Email                  | foaf:mbox              | Literal                       |
| Homepage               | foaf:homepage          | URL                           |
| About                  | dcterms:description*   | Literal                       |
| Dates Active           | dct:date               | String - EDTF                 |
| Has Authority          | madsrdf:isIdentifiedByAuthority | madsrdf:Authority    |

### madsrdf:Authority < skos:Concept

| Field                      | Namespace Term                      | Range                      |
| -------------------------- | ----------------------------------- | -------------------------- |
| Label                      | rdfs:label                          | Literal                    |
| Authority Source Note      | madsrdf:hasSource                   | madsrdf:Source             |
| RWO Described              | madsrdf:identifiesRWO               | madsrdf:RWO                |
| Pref [Auth Source] Heading | madsrdf:authoritativeLabel          | string                     |
| Bibliography               | ??                                  |                            |
| Bibliography URL           | ??                                  |                            |
| Created On                 | dct:created                         | string EDTF                |
| Identifies RWO             | madsrdf:identifiesRWO < foaf:focus  | madsrdf:RWO                |
| Modified On                | dct:modified                        | string EDTF                |
| Scope Note                 | madsrdf:scopeNote                   | Literal                    |
| SharedShelf Concept ID     | bf2:hasIdentifier                   | bf2:Identifier source:SharedShelf |
| SharedShelf Legacy ID      | bf2:hasIdentifier                   | bf2:Identifier source:SharedShelf |
| Source                     | dct:source                          | literal for auth datastore |
| Status                     | vs:term_status                      | literal                    |

### foaf:Person < schema:Person (entailed)

| Field                  | Namespace Term         | Range                         |
| ---------------------- | ---------------------- | ----------------------------- |
| Label                  | rdfs:label             | Literal                       |
| Preferred Name         | foaf:name              | Literal                       |
| Alternate Name         | skos:altLabel          | Literal             |
| Email                  | foaf:mbox              | Literal                       |
| Homepage               | foaf:homepage          | URL                           |
| Affiliation            | schema:affiliation     | schema:Organization           |
| About                  | dcterms:description    | Literal                       |
| Birth Date             | schema:birthDate       | schema:Date                   |
| Countries of Residence | foaf:basedNear         | foaf:SpatialThing             |
| Dates Active           | dct:date               |                               |
| Death Date             | schema:deathDate       | schema:Date                   |
| First Name             | schema:givenName       | literal                       |
| Gender                 | schema:gender          | schema:Male/Female or literal |
| Genre Specialization   | foaf:topic_interest    | OWL:Thing                     |
| Has Authority          | madsrdf:isIdentifiedByAuthority | madsrdf:Authority    |
| Last Name              | schema:familyName      | literal                       |
| Nationality            | schema:nationality     | schema:Country                |
| Place of Birth         | schema:birthPlace      | schema:Place                  |
| Place of Death         | schema:deathPlace      | schema:Place                  |

### foaf:Organization, foaf:Group, or schema:PerformingGroup

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Label                 | rdfs:label           | Literal             |
| Preferred Name        | foaf:name            | Literal             |
| Alternate Name        | skos:altLabel        | Literal             |
| Email                 | foaf:mbox            | Literal             |
| Homepage              | foaf:homepage        | URL                 |
| About                 | dcterms:description* | Literal             |
| Dates Active          | dct:date             | String - EDTF       |
| Has Authority         | madsrdf:isIdentifiedByAuthority | madsrdf:Authority |
| Associated Groups     | foaf:knows           | foaf:Agent          |
| Associated Style      | ??                   | ??                  |
| Genre Specialization  | foaf:topic_interest  | OWL:Thing           |
| Located at            | foaf:basedNear       |                     |
| Nationality           | schema:nationality   |                     |
| Date created          | dc:created           | String - EDTF       |
| Date dissolved        | ??                   |                     |
| Role                  |                      |                     |

## Events

### event:Event < schema:Event (entailed)

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Label                 | rdfs:label           | Literal             |
| Alternate Name        | skos:altLabel        | Literal             |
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

## Places / Geographic

### edm:Place < schema:Place

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Label                 | rdfs:label           | Literal             |
| Alternate Name        | skos:altLabel        | Literal             |
| Latitude (Point)      | wgs84_pos:lat        | Number              |
| Longitude (Point)     | wgs84_pos:long       | Number              |
| Altitude (Point)      | wgs84_pos:alt        | Number              |
| Parent Feature        | gn:parentFeature     | gn:Feature          |
| ISO Country Code      | gn:countryCode       | Literal             |
| Date                  | dc:date              | Date                |
| About                 | dct:description      | Literal             |
| Type                  |                      |                     |

## Topics (Concepts)

### skos:Concept

| Field                 | Namespace Term       | Range               |
| --------------------- | -------------------- | ------------------- |
| Alternate Name        | schema:alternateName |                     |
| Genre Specialization  |                      |                     |
| Date                  |                      |                     |
| Preferred Name        |                      |                     |
| Scope Note            |                      |                     |
| Summary               |                      |                     |
| Type                  |                      |                     |