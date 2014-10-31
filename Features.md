#List of Features

##Loading/Population of mdEditor  

###Formats
* Required
  * [ ] ADIWG JSON
  * [ ] mdEditor Native JSON
* Desired
  * [ ] ScienceBase JSON
  * XML
    * [ ] ISO-19115-2
    * [ ] ISO-19115-1
    * [ ] FGDC CSDGM
    * This will require parsing the XML by:
      * [ ] Client-side Javascript library (preferred)
      * [ ] Ajax request to an external service

###Methods
* Required
  * [ ] User loads an existing metadata record (partial or complete) into the online mdEditor by from their local machine.
    * [ ] Form upload
    * [ ] Drag-n-Drop
* Desired
  * [ ] User loads an existing metadata record (partial or complete) by providing a URL

##Output of mdEditor  

###Formats
* Required
  * [ ] ADIWG JSON
  * [ ] mdEditor Native JSON
  * XML
    * [ ] ISO-19115-2
    * This will require generating the XML using the mdTranslator  
* Desired
  * [ ] ScienceBase JSON
  * XML
    * [ ] ISO-19115-1
    * [ ] FGDC CSDGM
    * This will require generating the XML using the mdTranslator

###Methods
* Required
  * [ ] User save/exports a stand-alone metadata file to their local system.
* Desired
  * [ ] User save/exports a stand-alone metadata file via an external webservice.