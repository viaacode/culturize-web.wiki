
![logo-culturize-klei-web](https://user-images.githubusercontent.com/14292591/174084481-574397a4-d54b-4359-af57-546eb811b8c1.png)

## What is cultURIze-Web
CultURIze is an automated workflow to create and activate persistent URI’s for entities, managed by cultural heritage institutions. 
The workflow consists of three systems communicating with each other:
* collectionmanagementsystem (CBS), where users record metadata about cultural heritage objects
* integration plug-in, which enables communication between the CBS and the cultURIze webservice
* cultURIze webservice, which activates persistent URI’s and resolves them to a corresponding webresource

## Who needs cultURIze-Web
Registrars, curators and managers of small or medium cultural heritage collections. These heritage institutions need to have a more advanced digital infrastructure to set up this workflow (collectionmanagementsystem, integration plug-in, webserver) Others can set up the [manual cultURIze workflow](https://github.com/PACKED-vzw/CultURIze) for persistent URI's.

## How does it work
The workflow consists of two steps: 
#### Step 1. Create a persistent identifier and a persistent URI for an entity
This step should be executed by:
* the collectionmanagementsystem or; 
* the integration plug-in, using an external identifier generator such as NOID, that is activated by the collectionmanagementsystem 

The [requirements](https://github.com/viaacode/culturize-web/wiki/Requirements-collectionmanagementsystem-and-intergration-plug-in) for collection management system and integration plugin

#### Step 2. Activate a persistent URI
This step should be executed by the cultURIze webservice. 
In this step the information about the persistent URI and a webresource to which it should resolve has been sent to the cultURIze webservice. The webservice activates the resolving function and reports the status of the resolving back to the integration components. 

## Where do I start?