# Requirements Engineering
## Sources of Requirements by Tatar, Kierstein
### Stakeholders

	-Legislator
	-Authorities
	-Companies with software licenses
	-Financier / bank
	-Institutions
	-Public administration
	-Publicity
	-Press
	-Employees / programmer
	-Private customer / owner
	-Management
	-Nurse / doctor
	-Competition
	-Health insurance
	-Health related facilities
### Documents

	-Licenses: PDF-Reader
	-Laws: Datenschutzverordnung
	-Norms / standards for the medical field
	-Requirements documents for the PDF-Reader
	-Interface description
	-Description of competitive systems
	-Program description (goal / advantages)
	-Project description (structure / order of events / milestones)
	-Marketing plan (advertising in the health sector / magazines)
### Other Systems

	-Competitor systems
	-Predecessor systems (media archive)
	-Interfaces
	-Supporting Systems





## Stakeholder Analysis by Kierstein
![grafik](https://user-images.githubusercontent.com/121950416/236854501-d1bcd95c-7c98-48bd-8de0-2a65a33e82cb.png)

## Use Case Diagram by Aslanmirza, Tatar, Alnjjar, Kierstein

[Use Case Neu.pdf](https://github.com/Robin-Kierstein/SoftwareHeros/files/11453222/Use.Case.Neu.pdf)



## Primary Use Case 7 Search by Kierstein
**Name:**

7, Search Document

**Goal:**

Return a list of documents from the system based on input from the user

**Actors:**

User: either Owner or External user, System: the document management system

**Preconditions:**

The owner is registered and documents are uploaded to be viewed

**Success End Condition:**

All documents in the system that are related to the users input show up as a list

**Failed End Condition:**

Inform the user that the search was not successful and he should try again

Input from the previous search is not saved

**Trigger:**

User wants to search for document / selects search from a menu

**Main Success Scenario:**

1. The user selects search from a menu
2. The user gives input to find specific documents
3. The system returns a list of documents related to the user's input

**Extensions:**

3a. The system can’t find any related documents (return to step 2)

3b. The system is not able to execute the search (return to step 2)

**Sub-Variations:**

**Related Information:**

Performance Requirements:

* The system shall be able to return the list of documents within 1 second

* The systems search algorithm needs to be efficient

* The interface of the system needs to be user friendly

## Primary Use Case 5 View by Tatar

![image](https://github.com/Robin-Kierstein/SoftwareHeros/assets/102661973/d42c14c5-2756-4c94-a4df-6d84693ae725)


## Primary Use Case 5 View by Tatar 
**Name:** 5 View

**Goal:** Viewing all owned doucments. Viewing not owned document after request for authorization

**Actors:** User( Owner (Patient), External User( Nurse, Doctor) )

**Preconditions:** User is already registerd. Owner already uploaded file and file
form. Authorized has an accepted request

**Success End Condition:** User viewed wanted document

**Failed End Condition:** User can mark the Image as damaged, when the image isnt showing or is wrong. The owner can then check damaged Images and reupload them. If the Image isn't being able to be viewed the system opens an error message on the screen.

**Trigger:** User is searching for an document. Information that the document may
possess needs to be viewed. Preview before printing

**Main Success Scenario:**
1. User found wanted Document after #7 Search Document and wants to view it
2. Authorized places request for viewing rights.
3. Authorized is accepted to view the document
4. The document is viewed on the screen

**Extensions:**

3a. The Authorized got no answer on the request (repeat 2)

3b. The Authorized got declined.

3b1. User gives up and looks for a different Document which may also have the
information (continue with 1)

4a. wrong document is viewed or document is damaged

4a1. User marks Document as damaged

4b. Owner doesnt want External User to be able to view document anymor
4b1. Owner can change Authorization (See #8 Manage Authorization)

**Sub-Variants:** 6. Viewer may use device which cant view the Document types

**Related information:** Devices should support Document type viewing. Document
need to be in good quality. Viewing should not need to load longer than 5
seconds. Viewing field needs to be big enough to see all important details

## Primary Use Case 8 Manage Authorization by Aslanmirza

[Manage Authorization Use Case Diagramm.pdf](https://github.com/Robin-Kierstein/SoftwareHeros/files/11453420/Manage.Authorization.Use.Case.Diagramm.pdf)


**Name:** Manage Authorization #8

**Goal:** Manage and control access to resources within a system based on external user authorization levels.

**Actors:** Owner, External User.

**Preconditions:** The Owner has the necessary privileges to manage authorizations.

**Success End Condition:**
* The Owner successfully adds authorizations for external users in the system.
* The Owner successfully removes authorizations for external users in the system.
* External users access to resources according to their granted permissions in the system.
* External users interact with resources according to their granted permissions in the system.
* External users that are not received authorization are denied access to restricted resources in the system.


**Failed End Condition:**
* The System has not updated the authorization for the external users, and the Owner has not made any changes to the authorization.

**Trigger:** The External User send a request to receive authorization.

**Main Success Scenario:**
1.	In the system, the External User sends a request to receive authorization.
2.	In the system, the Owner adds authorization for a user.
3.	In the system, the user's authorization status is updated accordingly.
4.	In the system, External Users access resources according to their granted permissions.
5.	For the External Users a status message appears that the authorization was successful.

**Extensions:**

2a. The Owner needs to modify the authorization level of an existing user in the system.
2a1. The Owner updates the user's authorization level, granting or revoking specific permissions in the system. (Continue with step 3)
2a2.The Owner can deny the authorization for a user in the system. (The authorization attempt ends here) 
2a3. The Owner can remove the authorization for a user in the system. 

4a. Authorized User requests additional permissions in the system.
4a1. The Owner reviews the request and decides to grant the additional permissions in the system.  (Continue with step 5)
4a2. The Owner reviews the request and decides to deny the additional permissions in the System. (The authorization attempt ends here)


**Sub-Variants:** None

**Related Information:**
* The authorizations are role-based.
* The system does periodic review of external user authorizations to ensure they remain up-to-date and relevant.

## Quality Requirements and Constraints by Aslanmirza

**Quality Requirements:**

**Security:**
* All external user authorizations information have to be stored and transmitted securely, using encryption methods and secure protocols. 

**Usability:**
* Easy user (Owner) interface for managing authorizations.
* Clear error messages and notifications for external users when actions related to authorizations fail or when unauthorized access is attempted.

**Performance:**
* Must be able to process authorization requests and updates quickly and efficiently, ensuring minimal delays for users accessing resources.
* The system should be scalable to handle a large number of users and authorization levels without impacting performance.

**Reliability:**
* The system should provide consistent and accurate authorization management, preventing any inconsistencies or errors in user permissions.
* Regular backups and recovery procedures should be in place to maintain data integrity and ensure smooth operation in case of system failures or other issues.

**Maintainability:**
* Well-structured code to allow easy updates, bug fixes, and enhancements.
* Documentation should be thorough and up-to-date.

**Constraints:**

* Budget
* Time
* Resource Availbility

## Primary Use Case 2 Upload Document by Alnjjar

**Name:**
#2 Upload Document

**Goal:**
Allow Users (Owners or external Users such as Doctors and Nurses) to upload desired Documents to the system.

**Actors:**
User (Owner) or external User (Doctor, Nurse).

**Preconditions:** 
The User must be registered and logged in before attempting to upload.

**Successful End Condition:**
The User is able to upload the desired Document.

**Failed End Condition:**
The Owner is notified with a message if the Document upload was unsuccessful.

**Trigger:**
The User adds a Document to the system and attempts to upload it.

**Main Success Scenario:**
1. The User selects the desired Documents they wish to upload.
2. The User confirms the upload after verifying the Document's name.
3. The System saves The Document.
4. The upload is successful, and the User is notified with a confirmation message.

**Extensions:**
2.a.1If the User attempts to upload an unsupported Document type, they receive an error message(return to step 1).

**Sub-Variations:** None.

**Related Information:**
The system supports the following Document types: PDF, JPG, and PNG.

![Upload Document](https://github.com/Robin-Kierstein/SoftwareHeros/blob/main/Requirements%20Engineering/Upload%20Document%20final.jpeg)

##  Use Case 3 Fill in Metatags by Alnjjar

**Name:**
#3 Fill out Metadata

**Goal:**
Enable Users (Owners or external Users such as Doctors and Nurses) to add necessary information to uploaded Documents.

**Actors:**
User (Owner) or external User (Doctor, Nurse)

**Preconditions:**
The User must successfully upload a Document to the system.

**Successful End Condition:**
The User is able to fill in all required metadata fields for the Document.

**Failed End Condition:**
The User is notified with a message when they fail to fill in mandatory fields marked with a star.

**Trigger:**
The successful upload of a Document.

**Main Success Scenario:**
1. The User successfully uploads a Document to the system.
2. The User is able to fill in all important information for the Document, including the Name of the Doctor, Date, Address, and Prescribed Medication.
3. The metadata information is successfully added to the Document, and the User is notified with a message.

**Extensions:**
2.a.1 If the User fails to fill in all mandatory fields marked with a star, the Document remains in the system with a red mark indicating that the metadata is incomplete (continue to Step 3).

**Sub-Variations:**
None.

**Related Information:**
None.
