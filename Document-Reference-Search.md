

Document references may not exist but may needed be created "on-the-fly" in response to a Document Query request.  In other words there MAY NOT be pre-existing indices or set of references to a patient's documents at the FHIR endpoint which would result in an empty bundle being returned when using a normal FHIR Query (`GET [base]/DocumentReference?patient=[id]`).  Therefore, the [$docref operation](file:///Users/ehaas/Documents/FHIR/Argo-DSTU2/output/) has been defined to create and fetch patient DocumentReference Resources.

The following search criteria describe both these use cases.

**Searching pre-indexed documents:**

*Clients*

A client has connected to a server and fetched references to documents for a patient using:
 - `GET [base]/DocumentReference?patient=[id]`

A client **SHOULD** be capable of connecting to a server and fetching references to documents for a patient searched by type and/or date using:
 - `GET [base]/DocumentReference?patient=[id]{&type=[type]}{&period=[date]
 }`


*Servers*

 
A server is capable of returning at references to documents for a patient using:
  - `GET [base]/DocumentReference?patient=[id]`

 
 A server **SHOULD** be capable of connecting to a server and fetching references to documents for a patient searched by type and/or date using:

  - `GET [base]/DocumentReference?patient=[id]{&type=[type]}{&period=[date]
  }`

	
- A server has ensured that every API request includes a valid Authorization token, supplied via:Authorization: Bearer {server-specific-token-here}
- A server has rejected any unauthorized requests by returning an HTTP 401 Unauthorized response code.

**`GET [base]/DocumentReference?patient=[id]`**

*Support:* Mandatory to support search by patient.

*Implementation Notes:* Search for all documents for a patient. Fetches a bundle of all DocumentReference resources for the specified patient (how to search by reference).

*Response Class:*

- (Status 200): successful operation
- (Status 400): invalid parameter
- (Status 401/4xx): unauthorized request
- (Status 403): insufficient scope

Example:

[GET https://fhir-open-api-dstu2.smarthealthit.org/DocumentReference?patient=2169591](https://fhir-open-api-dstu2.smarthealthit.org/DocumentReference?patient=2169591)


**`GET [base]/DocumentReference?patient=[id]&type=[type]&period=[date]`**

*Support:* Optional to support search by patient and type and date range.

*Implementation Notes:* Fetches a bundle of all DocumentReference resources for the specified patient for a given time period and document type.  ([how to search by reference]), ([how to search by token]), and ([how to search by date]).

*Response Class:*

 - (Status 200): successful operation
 - (Status 400): invalid parameter
 - (Status 401/4xx): unauthorized request
 - (Status 403): insufficient scope

Example:

[GET https://fhir-open-api-dstu2.smarthealthit.org/DocumentReference?patient=2169591&type=34133-9&period=ge2016-01-01](https://fhir-open-api-dstu2.smarthealthit.org/DocumentReference?patient=2169591&type=34133-9&period=ge2016-01-01)


  [(how to search by reference)]: http://hl7.org/fhir/DSTU2/search.html#reference
  [(how to search by token)]: http://hl7.org/fhir/DSTU2/search.html#token
  [(how to search by date)]: http://hl7.org/fhir/DSTU2/search.html#date

