## Simpled-Reports
### This folder contains these following files and folders
* Common
  * This folder contains all that transformations which are used by every report. e.g. getToken.ktr, parseJson.ktr
* ExportJustifications
  * In this folder all justification reports are placed.
* ExportsTransactions
  * In this folder all Transaction reports are placed.
* ForTestingPurposes
  *  This folder contains some scripts which are use for testing or QA purpose. For example comparing output rows.
* gitignore
  * This file is use to ignore all that files whose changes we don't want to send to repository. We simply place path of that files into this file.
* copy-common-to-all-folders
  * This is a shell script which copies all files in common folders to each folder with pentaho scripts.
* create-and-deploy-package
  * This is also a shell script which is use for deployment purpose i.e. deploying project on cloudbees.
##  **Report Name:** Default Justification
**JIRA task:** pen-115

**Branch:** pen-115

**Parameters**

* **Token**: Token is provided by server which should contain bearer to access simpledcard's API.  
* **baseUrl**: This is base url using which API calls are being called.
* **companyId**: This is unique id of company whose report is required.
* **companyName**: This is name of company. 
* **startDate**: Date from transactions/justifications are required. Format is 2016-11-07T00:00:00.000Z
* **endDate**:  Date to transactions/justifications are required. Format is 2016-10-31T00:00:00.000Z
* **jsonCompany**: This is company setting Json which contains some useful field parameters which are following:
  * justificationtypes: Defines types of justifications to be include.
  * journal code: Journal code to be provided.
  * journal type: Journal type to be provided
  * includeJustifications: If include justification is provided and its value is 'Y' only then we will get justifications. 
    otherwise we will get only transactions. 
  * lineSepratorOutput: Type of separator can be defined in this field. e.g. comma(,) or semicolon(;) etc. 

* **jsonExport**: This json also contains fields use to export reports. It also specifies API settings. Follwing are expectd fields.
  * API Settings: It specifies X-API-Version and content type of API. 
  * Return Type: Type of export required e.g. sendAsFile, GetFile, API etc. 
* **transactionIdentifier**: Unique identifier provided each time report is run. 
### Flow of transformations
First of all token is provided to parameter when report is run then API returns transaction and justification jsons from start and end date provided in parameters. On successful return, jsons are being parsed into different fields. When includeJustification in json company is 'N' or it is not provided than only transactions are parsed and send to next transformation. Next in transformation step it calculates amounts, VATs and creates lines. Finally send response get variables and sends response according to return type provided in json export.    

### Changes made in pen-115

* **Wed May 24** :  pen-115 made default justifications modular

* **Thu May 25** : Replaced `\n in txnDescription` . Added detect empty steam in ParseJson so atleast one row will go to transformation.Transformation Handles the if there is not data to be returned to core application.

* **Thu May 25** : cleanup to deploy on server.

* **Tue May 30** : Change company settings of `Export_Justifications_Default_v1.kjb`, aslo added check for `includejustification = N` in parseJson(in javascript).

* **Tue May 30** : Aligned parse JsonCompany and Parse JsonExport in line(flow). To correct flow when includeJustification is 'N' otherwise parse Json export will not be accessed.

* **Tue May 30** : Added filter in parseJson using switch case, no justification lines will be created when `includeJustification = 'N'`.

* **Tue May 30** : Add check for JSON Company error handling in parseJson and kjb file.

* **Tue May 30** : pen-115: Fixed issue of date filtering.

* **Thu Jun 1**  : Added pasrsejson_v2 to common folder and included in default justification report.