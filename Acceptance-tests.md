Acceptance Test for "Change Home Address" #5

Scenario: Customer edits their home address.

“Given that I am a customer of the website
And I want to change my home address on my profile,
When I open "My Account" page,
And I click on the "Addresses" button
And I click on the "Edit" button for my shipping address
Then I should be able to replace my current shipping address to my new home address."

-------------------------------------------------------------------------------

Acceptance Test for "Search Bar Feature" fixes #9

Scenario: Customer searches for a product using the search bar

“Given that I am a customer of the website
And I want to find a specific product
When I open a sotre page
And I click on the search bar
And enter a item
And click on the search icon
Then I should see the item that I searched for"

-------------------------------------------------------------------------------

Acceptance Test for "Wish List User Story"

Scenario: Customer adds a product to the Wish list.

“Given that I am a customer of the website
And I want to add a product to my Wish list
When I open the product page
And I press on "Add to wish list" button
And I go to my wish list
Then I should see the product on my wish list"

-------------------------------------------------------------------------------

Acceptance Test for "Change Password as Admin" #28

Scenario: Change Password as Admin. (Success Case)

“Given that I am an admin of the website
And I want to change my password,
When I open "Manage Users" page,
And I click on the "Edit" button next to the admin user,
And replace my current password, with a new one that I have never used before,
And I repeat the password correctly to confirm,
Then the system would display a message saying that my password was changed successfully."


Scenario: Change Password as Admin. (Failure Case #1)

“Given that I am an admin of the website
And I want to change my password,
When I open "Manage Users" page,
And I click on the "Edit" button next to the admin user,
And replace my current password, with a new one that I have never used before,
And I repeat the password incorrectly to confirm,
Then the system would display a message saying that my password does not match and that I should re-enter it."


Scenario: Change Password as Admin. (Failure Case #2)

“Given that I am an admin of the website
And I want to change my password,
When I open "Manage Users" page,
And I click on the "Edit" button next to the admin user,
And replace my current password, with a new one,
And the new password is one that I have already used before,
Then the system would display a message saying that my password has already been used and that I should change it."

-------------------------------------------------------------------------------

Acceptance Test for "Change Ship From Address" #30

Scenario: Seller edits their ship from/warehouse address. (Success Case)

“Given that I am a seller of the website
And I want to change my ship from/warehouse address on my profile,
When I open "My Account" page,
And I click on the "Addresses" button
And I click on the "Edit" button for my ship from/warehouse address
Then I should be able to replace my current warehouse address to my new warehouse address."


Scenario: Seller edits their ship from/warehouse address. (Failure Case)

“Given that I am a seller of the website
And I want to change my ship from/warehouse address on my profile,
When I open "My Account" page,
And I click on the "Addresses" button
And I click on the "Edit" button for my ship from/warehouse address
If I forget to type in the Town/City in the address and leave it blank,
Then the system should give me a warning message telling me that I can't leave the box empty."

-------------------------------------------------------------------------------

Acceptance Test for "Remove Products From The Cart" #32

Scenario: Customer removes individual products from his cart directly. (Success Case)

"Given that I am a customer of the website
And I want to remove individual products from my cart directly
When I open my cart
And I see a list of all the items in my cart.
And I press on the "x" button besides an item that I want to remove
Then I should see this item removed from my cart.


Scenario: Customer removes individual products from his cart directly. (Failure Case)

"Given that I am a customer of the website
And I want to remove individual products from my cart directly
When I open my cart
And I see a list of all the items in my cart.
And I press on the "x" button besides a different item from the one I want to remove
Then I should see "UNDO?" button
When I press on "UNDO?" button
Then I should see the deleed item again in my cart.

-------------------------------------------------------------------------------

Acceptance Test for "Remove User" #29

Scenario: Admin deletes user account. (Success Case)

“Given that I am an admin of the website
And I want to delete an existing account,
When I open the users list page,
And I look for and find the specified user,
And I click on the delete button to remove the account, as per requested by the user,
And I click on the confirm button to confirm that I really do want to delete this user account,
Then the system will display a message saying that the user was successfully removed."


Scenario: Admin deletes user account. (Failure Case)

“Given that I am an admin of the website
And I want to delete an existing account,
When I open the users list page,
And I look for and find the specified user,
And I click on the delete button to remove the account, as per requested by the user,
And I click on the cancel button when asked if I really do want to delete this user account,
Then the system will not delete the user account and the user account will remain in the list."

-------------------------------------------------------------------------------

Acceptance Tests for "Seller post ads" #39

Scenario: Seller post ad. 

"Given that I am a seller on the website
I want to be able to add an image for the ad and link it to an available product.
When I open the section to post an ad
Using the upload button to upload the image
Then select an available product to link it to the ad.
Finally, Select preview.

- Success Case:
When I click on the ad, I'll be directed to the product page.

- Failure Case:
When I click on the ad, noting happen or get directed to the wrong product.

-------------------------------------------------------------------------------

Acceptance Tests for "Seller edit ads"#40

Scenario: Seller edit ad. 

"Given that I am a seller on the website
I want to be able to edit the image for the ad.
When I open the section to post an ad
Select edit existing ads
Using the upload button to upload new image
Select preview.

- Success Case:
The image displayed match the new one

- Failure Case:
The image displayed did not change

-------------------------------------------------------------------------------
