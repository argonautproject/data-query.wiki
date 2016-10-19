Welcome to the Argo-DSTU2 wiki!

##[Link](http://healthedatainc.com/go-ftp/Argo-DSTU2/) to current published version.

##See [Issues](https://github.com/Healthedata1/Argo-DSTU2/issues) for todos and issues.

###General approach:

initially just create the Structuredefinitions and add to Wiki:

1. create spreadsheets from the [argowiki](http://argonautwiki.hl7.org/index.php?title=Implementation_Guide#Requirements_per_Resource_Type)
   - create valuesets, codesystems and mappings from argowiki.
   - steps:
      - change metadata - see ![](https://github.com/Healthedata1/Argo-DSTU2/blob/master/metdatasheet-notes.png)
      - change tab name to match published.structure name in metadata =  "Argonaut-[Type]"
      - change Profile Name to match name in metadata = Argonaut [Type] Profile
      - Match to us-core STU3 spreadsheet ( copy and paste or add remove line one by one. )
          - check for element name changes between versions and review the IG text to check
      - update valuesets and references where needed to get to publish - create issues to to go back and fix.
         - for valuesets update **both** the ig.json file and daf.xml ig resource file.  use the url in the binding in the spreadsheet.
      - add spreadsheet to ig.json


1. update and edit all current issues from argowiki

If want to publish a complete IG then need to: 

1. update/copy templates and markdown files from [US-Core](http://hl7.org/FHIR/us/daf/2016Sep/daf-core.html)
   - qa ig for dstu2 conformance
1. add examples from argowiki
1. add conformance resource for server and client




