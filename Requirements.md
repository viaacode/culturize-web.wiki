# Requirements

The user should be able to (de-)activate persistent URI’s  managed by  the cultURIze webservice directly from a collectionmanagementsystem, thus making it possible to manage the persistent URI’s in the same system where other collection metadata is managed. The integration and the communication with the cultURIze webservice should be realised via the integration plug-in. 

The collectionmanagementsystem should fulfill following prerequisites:

The **collectionmanagementsystem** MUST:
* have specific fields where the persistent URI, the resource URL and the status of the resolving (active, not-active) could be stored
* it is also advised to store additional information about the history and the use of a specific persistent URI 
* have a function to start a workflow for creation of a new persistent URI (via own automated workflows or via the additional integration plugin and/or an NOID generator). the CBS must enable the user to choose between different formats of persistent URI’s defined earlier. 
* have a function to start a workflow of activation of a persistent URI (a button? or when a new record in a database is created? or..?)

The **integration plug-in** should fulfill following prerequisites:
1. The integration plug-in MUST be able to support these functionalities:
* creating a request for the cultURIze webservice to activate or deactivate the resolving of a persistent URI to a resource URL. This request should consist of the following information: a persistent URI, a resource URL where is should resolve to, action: ‘activate’ or ‘deactivate’
sending a query with this request to cultURIze webservice 
* accepting and interpreting the answer from the webservice per persistent URI publication.
* communicating the answer from the webservice to the collectionmanagement (the plug-in needs to access and/or update the fields where information about persistent URI is stored)

2. The integration plug-in SHOULD be able to:
* define different persistent URI formats, for example:
* * [VlaamseURI-StandaardVoorData](https://data.vlaanderen.be/cms/VlaamseURI-StandaardVoorData_V1.0.pdf) `http(s)://{domein}/{type}/{concept}(/{referentie})` 
* * [ARK-syntax](https://arks.org/about/ark-overview/) for heritage objects
* * other kinds of syntax for identification of concepts and persons 
* choose between earlier defined formats
* * creation of persistent URI according to a specific format

3. The integration plug-in COULD do this together with a NOID generator
* send the newly created persistent URI back to the collectionmanagement system where it should be stored with the other collection metadata (the plug-in needs to access and/or update the fields where information about persistent URI is stored)