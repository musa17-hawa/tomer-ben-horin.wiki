# Documents
## Use Case UML Diagram

<img width="619" height="786" alt="image" src="https://github.com/user-attachments/assets/5e696ce1-3d1e-416a-8a67-048b7460fbbe" />

* [Use Case UML Diagram.pdf](https://github.com/user-attachments/files/18867344/Use.case.diagram.3.pdf)



***

# 🎨 Artist Use Cases

## 1. Log In
**Brief Description:**  
Artists log in using their credentials to access their dashboards. Information is retrieved from the existing *Tomer Ben Horin Association* website.

**Actors:**  
- Artist  
- System  

**Preconditions:**  
- The artist has an existing account on the association’s website.  
- The system is online and available.  

**Basic Flow:**  
1. User navigates to the login page.  
2. User enters email/phone number and password.  
3. System verifies credentials.  
4. If valid, system retrieves artist info from the association website.  
5. System grants access to the dashboard.  

**Alternate Flows:**  
- If the user forgets their password, they can request a password reset.  

**Exception Flows:**  
- Invalid credentials → error message shown.  
- No existing account → system prompts user to register.  

**Postconditions:**  
- User is logged in and has access to their dashboard.  
- Artist’s profile is updated with information from the association website.  

---

## 2. Manage Artist Profile
**Brief Description:**  
Allows an artist to update and manage their profile, ensuring accurate personal and professional details.

**Actors:**  
- Artist  
- System  

**Preconditions:**  
- The artist is logged in.  
- The artist’s profile exists in the database.  

**Basic Flow:**  
1. User navigates to profile management.  
2. System retrieves current profile details.  
3. User edits fields (bio, contact info, portfolio, image, link).  
4. User saves changes.  
5. System updates and confirms the profile.  

**Alternate Flows:**  
- User discards changes and exits without saving.  

**Exception Flows:**  
- Missing/invalid fields → system prompts correction.  

**Postconditions:**  
- Profile updated successfully.  
- Updated data is stored and visible to admins.  

---

## 3. Registration for Exhibitions
**Brief Description:**  
Artists register for exhibitions by selecting events and submitting details.

**Actors:**  
- Artist  
- System  

**Preconditions:**  
- The artist is logged in.  
- Open exhibitions exist.  

**Basic Flow:**  
1. Artist opens the registration page.  
2. System displays available exhibitions.  
3. Artist selects an exhibition.  
4. System asks for confirmation.  
5. Artist submits registration.  
6. System records registration and sends confirmation.  

**Alternate Flows:**  
- Artist filters exhibitions by location, date, or type.  

**Exception Flows:**  
- Registration error → system notifies and asks to retry later.  

**Postconditions:**  
- Artist is successfully registered and can upload artworks.  
- Registration is stored for reference.  

---

## 4. Upload Artwork
**Brief Description:**  
Artists can upload artworks anytime, with the option to later associate them with exhibitions.

**Actors:**  
- Artist  
- System  

**Preconditions:**  
- The artist is logged in.  

**Basic Flow:**  
1. Artist navigates to **Upload Artwork**.  
2. System displays upload form.  
3. Artist enters artwork details (title, description, price).  
4. Artist confirms upload.  
5. System validates (required fields, file format).  
6. System stores artwork in profile.  
7. Artist may later link artwork to an exhibition.  

**Alternate Flows:**  
- Missing fields → system prompts correction.  
- Multiple artworks uploaded in one session.  

**Exception Flows:**  
- Invalid file format → upload rejected.  
- File too large or upload error → system shows error message.  

**Postconditions:**  
- Artwork stored in profile.  
- Artist can manage/view uploaded works anytime.  
- Artworks can later be linked to exhibitions.  

---

## 5. Verify Exhibition Availability for Registration
**Brief Description:**  
The system verifies whether exhibitions are open before allowing registration.

**Actors:**  
- Artist  
- System  

**Preconditions:**  
- The artist is logged in.  

**Basic Flow:**  
1. Artist navigates to **Exhibition Registration**.  
2. System shows exhibitions list.  
3. Artist selects one.  
4. System checks if registration is open.  
5. If open → continue registration.  

**Alternate Flows:**  
- Artist filters exhibitions before selecting.  

**Exception Flows:**  
- If closed → system shows message that registration is unavailable.  

**Postconditions:**  
- If open → artist can register.  
- If closed → artist must choose another exhibition.  

***

# 🛠️ Admin Use Cases

## 1. Log In
**Brief Description:**  
Admins log in using their credentials to access the system and manage exhibitions, artists, and related data.

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- The admin has an existing account.  
- The system is online and available.  

**Basic Flow:**  
1. Admin navigates to the login page.  
2. Admin enters email/phone and password.  
3. System verifies credentials.  
4. If valid, system grants access to the admin dashboard.  

**Alternate Flows:**  
- If the admin forgets their password, they can request a password reset.  

**Exception Flows:**  
- Invalid credentials → error message.  

**Postconditions:**  
- Admin is successfully logged in and has access to the dashboard.  

---

## 2. Export Artist List
**Brief Description:**  
Admins can export a list of registered artists in various formats for documentation or reporting.  

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- Admin is logged in.  
- Artist records exist in the system.  

**Basic Flow:**  
1. Admin navigates to **Export Artist List**.  
2. System shows available formats (e.g., XLSX).  
3. Admin selects format and initiates export.  
4. System generates file and provides download link.  

**Alternate Flows:**  
- Admin applies filters to export only specific artist data.  

**Exception Flows:**  
- If no artist records exist, system shows an error message.  

**Postconditions:**  
- Artist list is successfully exported and available for download.  

---

## 3. Get Notifications
**Brief Description:**  
Admins receive notifications about new registrations, submissions, and system alerts.  

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- Admin is logged in.  

**Basic Flow:**  
1. System detects relevant event (e.g., new registration, artwork submission).  
2. System generates and stores notification.  
3. System sends notification via email.  
4. Admin receives notification.  

**Alternate Flows:**  
- Admin enables/disables specific notification types.  

**Exception Flows:**  
- If delivery fails, the system retries later.  

**Postconditions:**  
- Admin is informed of important system updates.  

---

## 4. Edit Exported Artist File
**Brief Description:**  
Admins can edit the exported artist file before further use.  

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- Admin has exported the artist list.  
- File is in a supported format.  

**Basic Flow:**  
1. Admin opens the exported file.  
2. Admin edits artist details as required.  
3. Admin saves the modified file.  

**Alternate Flows:**  
- Admin applies additional filters before making edits.  

**Exception Flows:**  
- Unsupported file format → system prompts re-export.  

**Postconditions:**  
- Artist list is successfully modified and ready for use.  

---

## 5. Generate Labels
**Brief Description:**  
Admins generate labels for artworks, including artist details and exhibition info.  

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- Admin is logged in.  
- System contains artwork records.  

**Basic Flow:**  
1. Admin navigates to **Generate Labels**.  
2. System displays artworks list.  
3. Admin selects artworks.  
4. System generates printable labels.  
5. Admin downloads labels.  

**Alternate Flows:**  
- Admin customizes label content before generation.  

**Exception Flows:**  
- Missing artwork data → error message.  

**Postconditions:**  
- Labels are successfully generated and ready for use.  

---

## 6. Create New Exhibition
**Brief Description:**  
Admins create new exhibitions with event details and participation rules.  

**Actors:**  
- Admin  
- System  

**Preconditions:**  
- Admin is logged in.  

**Basic Flow:**  
1. Admin navigates to **Create New Exhibition**.  
2. System displays creation form.  
3. Admin fills in details (name, location, dates).  
4. Admin submits form.  
5. System saves exhibition.  

**Alternate Flows:**  
- Admin sets participation criteria before saving.  
- Admin chooses whether exhibition is open/closed for registration immediately.  

**Exception Flows:**  
- Missing required fields → system prompts completion.  

**Postconditions:**  
- Exhibition is successfully created and available in the system.  


## Risk Assessment

# 📊 Risk Assessment

| Risk                     | Description                                                                 | Impact / Likelihood     | Mitigation                                                                 | Agile Practice                                                                 |
|--------------------------|-----------------------------------------------------------------------------|-------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Admin Out of Reach**   | If the admin is unavailable during critical times, urgent operations (e.g., approving artist profiles) may be delayed. | Impact: High <br> Likelihood: Medium | Implement a backup admin system or automated approval process. Establish escalation protocols. | Address as an Epic/Story during backlog refinement; implement automated admin functions. |
| **Data Breach**          | Unauthorized access to artist data or artwork submissions.                  | Impact: High <br> Likelihood: Low | Implement encryption and role-based access controls. Regularly audit system security. | Add an Epic for *Improving Security* and include in Sprint Backlog. |
| **System Downtime**      | Unexpected downtime during critical events like exhibition registration.    | Impact: High <br> Likelihood: Medium | Use load balancing, redundant servers, and version control for rollbacks.   | Include as a high-priority story in Sprint Planning with measurable uptime goals. |
| **Misaligned User Expectations** | Artists may misunderstand features, leading to dissatisfaction.          | Impact: Medium <br> Likelihood: High | Provide tutorials, walkthroughs, and gather user feedback during Sprint Reviews. | Create user stories for education; collect feedback during Sprint Demo sessions. |
| **Development Bottlenecks** | Team may face delays due to poor story definition or context switching.     | Impact: Medium <br> Likelihood: Medium | Enforce Work-in-Progress (WIP) limits; split tasks into smaller units with clear DoD. | Apply WIP limits and use Sprint Planning to break down tasks effectively. |

* [Risk Assessment.pdf](https://github.com/user-attachments/files/18867359/Risk.Assessment.pdf)

***


