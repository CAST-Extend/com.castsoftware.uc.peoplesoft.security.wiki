Welcome to the com.castsoftware.uc.peoplesoft.security wiki!
# Introduction

This extension adds custom quality rules on top of PeopleSoft standard quality rules. Rules are computed by Extension SDK at application level. Violations are attached to PeopleCode objects.

# CAST AIP compatibility

This extension requires and depends on Technology Extension for PeopleSoft v5.0.x.
Please refer to appropriate Technology Extension for PeopleSoft's version release notes: 
[CASTAIPcompatibility](http://doc.castsoftware.com/display/DOCEXT/PeopleSoft+5.0+-+Release+Notes#PeopleSoft5.0-ReleaseNotes-CASTAIPcompatibility)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png      | 


# Installation instructions

Select the following custom extension:

**com.castsoftware.uc.peoplesoft.security.5.0.4**, seen in Manage Extension dialog as:
**Technology Extension For Peoplesoft - Custom Security Rules add-on**

a dependency has been set to install automatically com.castsoftware.peoplesoft.5.0.3

# What results can you expect?
New quality rules will be visible in CAST Dashboards.
They are all contributing to Technical Criteria **"Secure Coding - Input Validation"**

