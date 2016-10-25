Introduction
------------

The Argonaut Document access profile is based on the IHE MHD specifications. It differs from the IHE specifications in a few respects:

-   only read access to documents is provided at this time
-   the full conformance requirements are looser (some required fields are not required, some IHE required behaviours are not required, folders and manifests not in scope)
-   SMART on FHIR is used for security instead of IUA
-   the patient query parameter (see MHD) is not required but may be used

Transactions
------------

An argonaut conformant server provides the following FHIR interactions:

-   search DocumentReference
-   read DocumentReference
-   fetch Document

POST/PUT/DELETE interactions are not supported.

Security
--------

SMART on FHIR authorization is required. Servers SHALL implement user authentication in a manner consistent with SMART on FHIR using the Argonaut profile. Agents SHALL request the scope User/DocumentReference.read or Patient/DocumentReference.read (either).

Audit/ATNA is performed at the discretion of host. At this time there is no requirement to publish the audit trail, though this may be reviewed in the future.

Return Formats
--------------

Argonaut servers SHALL support both JSON and XML as requested by the client.

Search Interaction
------------------

GET \[base\]/DocumentReference?\[params\]

The following search parameters SHALL be supported

-   subject
-   subject.identifier
-   identifier
-   created
-   period

Either subject or subject.identifier must be provided in every search.

The following search parameters SHOULD be supported (note: these SHALL be supported in IHE)

-   author.given
-   author.family
-   status
-   class
-   type
-   facilityType
-   event
-   confidentiality
-   format

Read Interaction
----------------

note: this interaction is not described or required by IHE - it is assumed that searching through the DocumentReference resources will find the relevant DocumentReference, and there is no need for retrieving an individual Document reference. However this is useful if some other resource refers directly to a document reference, and it's simple to provide, so an Argonaut server SHALL support it.

GET \[base\]/DocumentReference/id

DocumentReference rules
-----------------------

-   there SHALL be an identifier
-   there SHALL be one format
-   there SHALL be one content
-   the content SHALL Have a contentType
-   the content SHALL have a url

The url SHALL be an https address at which the actual document can be retrieved. This MAY be a /Binary/ resource, or it may be a direct reference to some other address that returns the document.

Fetch Document
--------------

GET \[url\]

Rules for this interaction

-   the URL may refer to a /Binary/\[id\] address on the server, but may not
-   the URL may have a parameter that identifies the patient e.g. GET \[url\]?patient=. Argonaut servers SHOULD not require this parameter, but SHALL allow it to be provided, and SHALL check that it is correct if it is provided (IHE compatibility reasons)
