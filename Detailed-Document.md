# Documents
## Use Case UML Diagram
* [Use Case UML Diagram.pdf](https://github.com/user-attachments/files/18867344/Use.case.diagram.3.pdf)

<img width="619" height="786" alt="image" src="https://github.com/user-attachments/assets/5e696ce1-3d1e-416a-8a67-048b7460fbbe" />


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

## Admin Use Cases
* [Use Cases For Admin.pdf](https://github.com/user-attachments/files/18867282/Use_Cases_Document_for_Admins.pdf)

## Risk Assessment
* [Risk Assessment.pdf](https://github.com/user-attachments/files/18867359/Risk.Assessment.pdf)

***


