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
                    - *preferred* : Always present when *sourceDetail* is present and not an empty list. Boolean. Gives preferred term source detail if there are multiple.
                    - *term* : Always present when *sourceDetail* is present and not an empty list. Just repeats the value from *page*, above.
                    - *sourceTypeId* : Always present when *sourceDetail* is present and not an empty list. Gives Artstor sourceType identifier number, no idea what the identifier links to (all look the same, although some VIAF, some LC, etc.).
                    - *sourceTypeText* : Always present when *sourceDetail* is present and not an empty list. All say 'Page no'. Think this is an Artstor display thing. Have no meaning here.
                - *preferred* : Always present when *termSource* is present and not an empty list. Boolean. Gives preferred termSource if there are multiple.
                - *name* : Always present with *termSource* is present. String. Name of the source the term was taken from. Some say 'NO SOURCE'. Looks like a citation form of each Source Resource's name.
            - *name* : String. literal form of the name. Last Name, First Name where applicable. Nicknames where all that's known. Some include life dates (error?). Some Organizations (with place of activity in parentheses - again, error?).
            - *language* : All empty lists.
            - *_id* : Always present when *term* is present. Identifier, always 10 digits. Applies to SharedShelf identifiers for the term.
            - *displayText* : Not always included when *term* is present. Always 'NA' when it is present.
            - *displayTerm* : Not always included when *term* is present. Boolean. gives 'False' in all cases used here.
    - *createdOn* : Always used. Gives date the record was created on as a string. Date string is formatted like so: YYYY/M/DD H:MM:S (single digit or double digit as applicable for month, hour, but days are always double digits.)
    - *modifiedOn*: Always used. Gives date the record was modified on as a string. Appears to use creation date as original modification date. Date string is formatted like so: YYYY/M/DD H:MM:S (single digit or double digit as applicable for month, hour, but days are always double digits.)
    - *contributors*: Not always used. Looks like it would give a result similar to *roles*, but all values currently stored are dicts with *count* as 0 and no other fields.
        - *count* : number of contributors attached to this resource / concept. all 0 in comm.
    - *nationalities* : Always used. Gives a dictionary, similar structure to *roles*:
        - *count* : number of nationalities attached to this resource / concept.
        - *nationality*: list of dicts for each nationality, len of this list given in count.
            - *_id* : Always present when *nationality* is not an empty list. Identifier, all digits, variable length. One has probable error value of '$oid'.  Applies to SharedShelf identifiers for the nationality.
            - *preferred* : Always present when *nationality* is not an empty list. Boolean. Gives preferred nationality if there are multiple.
            - *name* : String, name of the nationality. Not sure if taken from any controlled vocabulary. examples: "American", "Edo (Japanese)", "African-American", "Icelandic", etc.
    - *userName*: Always present. Email address as string. Email address of the user who created or modified the metadata record. Have one instance of 'undefined@undefined.org'.
    - *modifiedUserDisplayName*: Always present. Various forms of the name or email of the user who created or modified the metadata record. Field has a few 'undefined'.
    - *modifiedUserLastName* : Not always present. Last name of the user who created or modified the metadata record.
    - *modifiedUserADLId* : always used, always just 6 digits. Identifier of some sort for the user who edited the metadata record, I believe.
    - *userADLId* : always used, always just 6 digits. Identifier of some sort for the user who edited the metadata record, I believe. Not sure how it differs from *modifiedUserADLId* (above) - this is the creator, above is the modifier?
    - *preferredGender* : Not always present. Str value, only options used at least in this dataset are 'Male' / 'Female'. Not sure how it differs from gender fields in the *biography* field.
    - *preferredTerm* : Always present. Str value, the name of the Agent entity. Does not have the additional qualifiers of the *displayText*, although some of the terms have place of activity and life dates. Same values as *name* in the *terms* field, above?
    - *userDisplayName* : Always present. Another string for the display name of the user who created or modified the metadata record.
    - *userFirstName* : Always present. Another string for the first anme of the user who created or modified the metadata record.
    - *conceptLevel* : Always present. Str value, always 'COMMUNITY'. Something to do with reuse of the terms in other Artstor or Sharedshelf projects, I'd imagine.
    - *instituteId* : Always present. 5 digit number (int) I think representing the institution (Cornell) of the users who created/edited/maintain the metadata records.
    - *modifiedUserName* : Always present. Another string for the email of the user who created or modified the metadata record.
    - *displayInstituteName* : Always present. Always 'Cornell'. Display name (string) of the institution of the users creating/editing/maintaining the metadata records.
    - *bibliographies* : Always present. I think these are dictionaries of bibliographies available on external sources. Same structure as *roles*.
        - *count* : number of bibliographies attached to this resource / concept.
        - *bibliography* : list of dicts for each bibliography, len of this list given in count.
            - *preferred* : Always present when *bibliography* is present and not an empty list. Boolean. Gives preferred bibliography if there are multiple.
            - *sourceId* : Artstor identifier (int stored as str) for the bibliography (or the bibliography source?).
            - *sourceText* : Some text explaining the bibliography source (title of the website, for example).
            - *url* : URL to the bibliography in the external source.
    - *recordType* : Always present. String. 'PERSON' or 'CORPORATE BODY' are options used in this dataset. Appears to be the Agent type of the resource described in the record.
    - *stateText* : Always present. String. 'AUTHORITY'. Not sure what this represents - do they stores authorities versus other types of records?
    - *userLastName* : Not always present. Another form of the last name (as a string) of the user who created or modified the metadata record.
    - *statusText* : Status of the record? Always present, gives string value. All values in this dataset are 'Provisional'. Imagine this is for record status, like invalid, withdrawn, active, etc. Just a guess.



local_authorities/artstor_localNames.json

Places
=======



Events
=======