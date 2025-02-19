## Functional Requirements

**1. Authentication**

* Users and administrators can log in using mobile number and/or email and password
* System verifies credentials against existing user database


**2. Exhibition Management**

* Users can add images to specific exhibitions
* Administrators can edit, activate, or deactivate existing exhibitions


**3. Data Management**

* Administrators can export artist lists and manage exhibition data*
* System supports multiple data export formats*


## Non-Functional Requirements

**Data Formats**

**1. Date-Time Format: dd/mm/yyyy (IST)**

* Leading zeros required for single-digit days and months
* Year must be expressed in full four digits
* Forward slashes (/) must be used as separators

**2. Image Formats: JPEG/PNG (maximum 2MB)**

* Preferred for images requiring transparency
* Maximum file size: 2 megabytes (2MB)
* Best for web display of artwork photographs


**3. Export Formats: CSV, XLSX, XLX**

* Microsoft Excel 2007 and newer format
* Multiple worksheets not supported
* First row must contain column headers