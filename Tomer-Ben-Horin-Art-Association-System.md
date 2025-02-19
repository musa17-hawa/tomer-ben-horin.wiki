## About


The **Tomer Ben Horin** Art Association was established in memory of **Tomer Ben Horin, an artist, creator, and academic**. Born on July 20, 1983, in Haifa, Tomer was a multidisciplinary artist who worked in painting, photography, writing, music, and acting for nearly 20 years. The association aims to support emerging artists by providing them with platforms to showcase their work.

***

## System Overview

This system manages artist registrations, exhibitions, and artwork submissions for the Tomer Ben Horin Art Association. It provides interfaces for both artists and administrators to manage exhibitions and artwork submissions effectively.

***

## Requirements
### Functional Requirements

**1. Authentication**

* Users and administrators can log in using mobile number and/or email and password
* System verifies credentials against existing user database


**2. Exhibition Management**

* Users can add images to specific exhibitions
* Administrators can edit, activate, or deactivate existing exhibitions


**3. Data Management**

* Administrators can export artist lists and manage exhibition data*
* System supports multiple data export formats*


### Non-Functional Requirements

**Data Formats**

**1. Date-Time Format: dd/mm/yyyy (IST)**

**2. Image Formats: JPEG/PNG (maximum 2MB)**

**3. Export Formats: CSV, XLSX, XLX**

## Risk Assessment

***

| Risk                         | Impact | Likelihood | Mitigation                                            | Description                                                                                                                                     |
| ---------------------------- | ------ | ---------- | ----------------------------------------------------- | -----------------------------------------------------                                                                                           |
| Admin Unavailability         | High   | Medium     | Implement backup admin system and automated approvals | If the admin is unavailable during critical times, system operations such as approving artist profiles or handling urgent issues may be delayed |
| Data Breach                  | High   | Low        | Implement encryption and role-based access            | Unauthorized access to artist data or artwork submissions.                                                                                      |
| System Downtime              | High   | Medium     | Use load balancing and redundant servers              | Unexpected server downtime during critical events like exhibition registration                                                                  |
| Misaligned User Expectations | Medium | High       | Provide detailed tutorials and user guidance          | Artists may misunderstand system features, leading to dissatisfaction.                                                                          |
| Development Bottlenecks      | Medium | Medium     | Implement WIP limits and clear task definition        | The team may face delays due to context switching or poorly defined stories.                                                                    |

***

## Contributing
_This project is maintained by the development team at Tomer Ben Horin Art Association. For any queries or contributions, please contact the system administrators._

***

Last Updated: February 19, 2025