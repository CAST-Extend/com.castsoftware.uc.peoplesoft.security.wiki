Welcome to the com.castsoftware.uc.peoplesoft.security wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Progress Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.
***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction

This extension adds custom quality rules on top of PeopleSoft standard quality rules. Rules are computed by Extension SDK at application level. Violations are attached to PeopleCode objects.

# CAST AIP compatibility

| CAST AIP release       | Supported |
| -----------------------|-----------|
| AIP 8.3.6 to 8.3.41+ |![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |
| AIP 8.3.x (x < 6) |![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |
| AIP 8.2.12 to 8.2.16 |![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |
| AIP 8.2.x (x < 12) |![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |

This extension requires and depends on Technology Extension for PeopleSoft v5.0.x or v5.1.x
Please refer to appropriate Technology Extension for PeopleSoft's version release notes: 
[CASTAIPcompatibility for PeopleSoft 5.0.x](http://doc.castsoftware.com/display/DOCEXT/PeopleSoft+5.0+-+Release+Notes#PeopleSoft5.0-ReleaseNotes-CASTAIPcompatibility)     
[CASTAIPcompatibility for PeopleSoft 5.1.x](https://doc.castsoftware.com/display/TECHNOS/PeopleSoft+5.1+-+Release+Notes#PeopleSoft5.1-ReleaseNotes-CASTAIPcompatibility)


# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CSS3 and CSS4 | Oracle | Microsoft |
|:----:|:------:|:--------: |
|   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 


# Installation instructions

Select the following custom extension:

**com.castsoftware.uc.peoplesoft.security.5.x.y**, seen in Manage Extension dialog as:
**Technology Extension For Peoplesoft - Custom Security Rules add-on**

5.0.x

Note: a dependency has been set with com.castsoftware.peoplesoft.5.1.8, so you don't need to select the latter, it will be downloaded and installed automatically. This is to ensure com.castsoftware.uc.peoplesoft.security is never installed alone.

# Configuration instructions

Once registered, this extension is integrated to the normal process of a PeopleSoft analysis.
If installed after a first PeopleSoft snapshot, the specific quality rules must be imported from Dashboard Service prior the first snapshot with security rules:
* Edit Dashboard Service
* Import Assessment Model ( for AIP 8.2.x)

If installed on a fresh triplet, a unique Import Assessment Model is sufficient. Both standard PeopleSoft quality rules and custom PeopleSoft security quality rules will be imported from Dashboard Service to CMS Assessment Model.

Please note this operation (Import Assessment Model) in **no more required with AIP 8.3.0 and above**.

# Operation instructions

After each analysis, it is important to check manually (can be automated) the SDK application level log file.
Only this file will tell if the specific processing has been performed correctly.
The file name was _ApplicationExtensions.castlog_, and now **ApplicationExtensions-20190504-151734.castlog**.
Location was in _LISA folder_ and now since 8.3.x in normal Log folder.
The log can be found from CAST MS task list as follow:

![Select task corresponding to Application Level extensions execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/ope_guide_select_task_001.png)

Then click on the link in **Statistics** panel, and check the log messages.
![Sample log with correct execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/ope_guide_appext_log_sample001.png)

Normal log messages: TOBE listed here.

Abnormal execution will be reported as an uncaught exception, or other managed message.

# What results can you expect?

New quality rules will be visible in CAST Dashboards.
They are contributing to following Technical Criteria (see below tables) :   

## List of quality rules - per technical criteria

| 66062       | Secure Coding - Input Validation                                      | since release | 
| ------------|:----------------------------------------------------------------------|:--------------|
| 2104820     | Avoid SQL injection vulnerabilities in PeopleCode ( CWE-89 )          |5.0.0|
| 2104822     | Avoid XSS injection vulnerabilities in PeopleCode ( CWE-79 )          |5.0.0|
| 2104824     | Avoid File Path manipulation vulnerabilities in PeopleCode ( CWE-73 ) |5.1.3|
| 2104826     | Avoid OS Command injection vulnerabilities in PeopleCode ( CWE-78 )   |5.1.3|
| 2104828     | Avoid Log Forging vulnerabilities in PeopleCode ( CWE-117 )           |5.1.3|
| 2104836     | Avoid using XML DTD validation leading to External Entity Reference (XXE) in PeopleCode (CWE-611)           |5.2.0|

| 66064       | Secure Coding - Weak Security Features                                | since release | 
| ------------|:----------------------------------------------------------------------|:--------------|
| 2104830     | Avoid dangerous File upload in PeopleCode (CWE-434)                   |5.2.0|
| 2104832     | Avoid weak hash algorithm in PeopleCode (CWE-328)                     |5.2.0|
| 2104834     | Avoid weak encryption algorithm in PeopleCode (CWE-327)               |5.2.0|



# Limitations / Known issues
The quality rules computed by this extension do not filter out the Vanilla violations.   
Standard PeopleSoft quality rules do filter them out (since PeopleSoft Analyzer 5.1.0).   
So this is a feature that is misaligned, and could be fixed soon (detected with 5.1.4 on 11/09/2020).   

# Potential enhancemen
Add a bookmark for the input (data aquisition), so each violation has 2 bookmarks : source and sink.   

# Extension versions Release Notes

## Version 5.0.4
Initial version. Package initialization. Not for use.

## Version 5.0.5
First functional version.

## Version 5.0.6
Refined version. Tested in multiple environments.

## Version 5.0.7 (unpublished)
New icon.     
Upgrade of SDK application level API to cast_upgrade_1_6_2, and link to open_source_file instead of my_open_source_file to fix an exception:    
`UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 1921: character maps to <undefined>  ` 

## Version 5.1.3
Addition of 3 new quality rules  
Upgrade of SDK application level API to cast_upgrade_1_6_5

## Version 5.1.4
Addition of tags on custom quality rules for Engineering Dashboard and Report Generator standard compliance templates   
Addition (in advance of wave2) of 4 new quality rules in metric tree  (non yet computed)   

## Version 5.2.0
Addition of 4 new quality rules, see above paragraph 'List of quality rules - per technical criteria'  

## Version 5.2.1
Moved `localSiteDiagnose` for all 9 QRs from `DSS_DIAG_SCOPE_GENERIC_NUM` (generic for SDK rules) to `PSOFT_DIAG_SCOPE_PROP` (as already cloned for 7 of the 9 standard QRs computed with SDK).  
This fixes the limitation / disalignment of the 9 custom security QRs not filtering the Vanilla violations.   
 
## Version 5.2.2
Changes in last 4 new quality rules: new refined target patterns for identification.    This will change the results for these 4 QRs.   

## Version 5.2.3
Update of tags with new OWASP Top Ten 2021 and Top 25 2021, from com.castsoftware.qualitystandards.20220418.0.0-funcrel       
Update of dependency to com.castsoftware.qualitystandards.20220418.0.0-funcrel). This make the tag's description visible with a Tooltip in Dashboard (mouse over) since ED 2.6.0-funcrel, See RNs at https://doc.castsoftware.com/display/DASHBOARDS/2.6#feature-improvements       