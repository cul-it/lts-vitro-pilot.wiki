Data Dumps
==========

local_authorities/artstor_commNames.json
----------------------------------------

Covers agents? Some Persons, some Organizations... need to confirm.

**Fields:**

- *_id/$oid*
    - Always a hash-looking identifier value, stored as str.
    - Probably SharedShelf database specific.
- *_class*
    - Always str value of 'org.artstor.vw.name.service.data.ConceptDetail'
    - Probably relates to Java class
    - Could perhaps roughly relate to RDF Class (these are all skos:Concept ?)
- *conceptDetailInfo* :
    - *roles*
        - *count* : number of roles attached to this resource / concept
        - *role* : list of dicts for each role, len of this list given in count. Always used, it appears, in comm.
            - *_id* : all digits, looks closer to a shareable SharedShelf or Artstor Identifier for the role (instead of a database hash)
            - *preferred* : boolean. Guessing if this is the preferred role, if multiple are given.
            - *name* : strings for the role name. Not normalized (some capitalized, others not, etc.). Could be matched to Getty AAT? MARCRel?
    - *displayText* : Not always used. Gives a str. The string is, basically, the unique access point or heading. Confirms that artstor_commNames are all Agents of some sort. Heading structure: Name (Description of some sort - genre, role, lifedates) [identifier] - CORNELL . Will want to keep as is? Thinking we can strip identifier and the '- CORNELL' bits, normalize, clean up the qualifiers in parenthesis.
    - *modifiedUserADLId* : always used, always just 6 digits. Identifier of some sort for the user who edited the metadata record, I believe.
    - *notes* : Not always used. Similar structure to *roles*.
        - *count* : number of notes attached to this resource / concept.
        - *note* : list of dicts for each note, len of this list given in count.
            - none actually given in Comm, so can't say what these are or structure.
    - *batchName* : Always used, always just a str saying 'Cornell'.
    - *conceptId* : Always used. Sharedshelf identifier for the concept. 10 digits. The identifier that appears in the *displayText* field.
    - *batchId* : Always used, always number 21. Sure it has something to do with Sharedshelf internal workings for loading the "Cornell" batch.
    - *modifiedUserFirstName* : Always used. First name of the user who modified the metadata record. Sometimes 'undefined', sometimes an email address.
    - *biographies* : Not always used. Similar structure to *roles*. Contains general information about the entity/resource in parsed form.
        - *count* : number of biographies attached to this resource / concept.
        - *biography* : list of dicts for each biography, len of this list given in count.
            - *preferred* : Always present when *biography* is present. Boolean. Gives preferred biography if there are multiple. Similar, perhaps, to Getty use of biography.
            - *name* : Not always present when *biography* is present. String, mix of stuff. Is the qualifier part of the *displayText* field, above. Some dates, some period active, etc. More like the rdfs:label value of the biography resource (if thinking RDF) ; it is a loosely defined literal field storing "biographical" information for the sake of identification of the heading.
            - *_id* : Always present when *biography* is present. Identifier, all digits, variable length. Applies to SharedShelf identifiers for the biography.
            - *deathPlace* : Not always present when *biography* is present. Just appears once, gives '_id' of None. ?
            - *deathDate* : Not always present when *biography* is present.
                - *year* : 4 digits, year of death.
                - *epoch* : all 'AD'. Imagine counterpart is 'BC'.
            - *birthDate* : Not always present when *biography* is present. Same structure as deathDate.
                - *year* : 4 digits, year of death.
                - *epoch* : all 'AD'. Imagine counterpart is 'BC'.
            - *genderId* : Not always present when *biography* is present. Just gives a 8 digit identifier of some sort, but the identifier is stored as a str (not int). '11309227' == 'Male', '11309228' == 'Female'.
            - *gender* : Not always present when *biography* is present. Gives either 'Male' or 'Female'. Uncertain what other options there are.
            - *birthPlace* : Not always present when *biography* is present. Just appears once, gives '_id' of None. ?
    - *terms* : Always used. Gives the actual resource names as dictionary, similar structure to *roles*.
        - *count* : number of terms attached to this resource / concept.
        - *term* : list of dicts for each term, len of this list given in count.
            - *preferred* : Always present when *term* is present. Boolean. Gives preferred term if there are multiple.
            - *termSource* : Always present when *term* is present. List of dicts, similar to nested *roles*, perhaps. Dicts give the following fields:
                - *_id* : Always present when *termSource* is present. Identifier, all digits, variable length. Applies to SharedShelf identifiers for the termSource resource.
                - *page* : Not always present when *termSource* is present. Not at all a page value. Sometimes an id.loc.gov URL (not URI, gives .html file ending), sometimes just the LoC identifier (e.g., 'n123456'), one 'Online' value, one VIAF URI.
                - *sourceDetail* : Always present when *termSource* is present, although sometimes just an empty list. Was this originally to have SharedShelf authorities align with the Getty usage of bibo:Document / bibo:DocumentPart for something approaching an 860 in MARC Authorities? Gives list of dictionaries that expand on the *page* value, above.:
                    - *preferred* : Always present when *sourceDetail* is present and not an empty list. Boolean. Gives preferred term source if there are multiple.
                    - *term* : Always present when *sourceDetail* is present and not an empty list. Just repeats the value from *page*, above.
                    - *sourceTypeId* : Always present when *sourceDetail* is present and not an empty list. Gives Artstor sourceType identifier number, no idea what the identifier links to (all look the same, although some VIAF, some LC, etc.).
                    - *sourceTypeText* : Always present when *sourceDetail* is present and not an empty list. All say 'Page no'. Think this is an Artstor display thing. Have no meaning here.
                - *preferred* :
                - *name* :
            - *name* : String. literal form of the name. Last Name, First Name where applicable. Nicknames where all that's known. Some include life dates (error?). Some Organizations (with place of activity in parentheses - again, error?).
            - *language* : All empty lists.
            - *_id* : Always present when *term* is present. Identifier, always 10 digits. Applies to SharedShelf identifiers for the term.
            - *displayText* : Not always included when *term* is present. Always 'NA' when it is present.
            - *displayTerm* : Not always included when *term* is present. Boolean. gives 'False' in all cases used here.
    - createdOn
    - modifiedOn
    - contributors
    - nationalities
    - userName
    - modifiedUserDisplayName
    - modifiedUserLastName
    - userADLId
    - preferredGender
    - preferredTerm
    - userDisplayName
    - userFirstName
    - conceptLevel
    - instituteId
    - modifiedUserName
    - displayInstituteName
    - bibliographies
    - recordType
    - stateText
    - userLastName
    - statusText



local_authorities/artstor_localNames.json

Places
=======



Events
=======