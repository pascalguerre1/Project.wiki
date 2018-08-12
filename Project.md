# Welcome to Project appJustice!
### Description
The goal of this project is to design and create a website that will allow users to view and write <b>Reviews</b> about attorneys and also provide them a <b>Rating</b>.
This website will be a tool to help users make informed decisions when looking for hiring an attorney.
Users will be able to search attorneys by Name/State/City and area of expertise.

### Problem statement (related to the development of the website)
* Learn how to use a Wireframe tool to create the design of the website 
* Learn how to create/search/update a database
* More to come...
### For each human user, here is a list of goals the user could accomplish using our Website
* <u><b>Anonymous User:</b></u>
1. Search for and see reviews of attorneys
2. Create a profile as a <b>User1</b>(client) or <b>User2</b>(attorney)
* <u><b>Registered User1:</b></u>
1. Search for and see reviews of attorneys
2. Update/Edit profile
3. Write and Submit/Post reviews of attorneys
* <u><b>Registered User2:</b></u>
1. Search for and see reviews of attorneys
2. Update/Edit profile
3. Request <b>Admin User</b> to remove a review from <b>User1</b> while providing a valid reason with supporting evidence
* <u><b>Admin User:</b></u>
1. Search for and see reviews of attorneys
2. Read/Delete <b>User1</b> and <b>User2</b>
3. Read/Delete a review from <b>User1</b> and <b>User2</b>
### For each human user, here is a list of relations with domain objects
* <b>User1</b> creates <b>Reviews</b> and provide <b>Rating</b> of attorneys
* <b>User2</b> receives <b>Reviews</b> and <b>Rating</b> from User1
* <b>Admin User:</b> removes <b>Reviews</b> and <b>Rating</b> from User1
* <b>Admin User:</b> receives request to remove <b>Reviews/Rating</b> and supporting documents from User2
### For each domain object, here is a list of relations with other domain objects
* Overall <b>Rating</b> for User2 is made up of many <b>Ratings</b>
* Law firm object can include multiple User2 and have a Rating and calculated from individual User2 ratings included in it

