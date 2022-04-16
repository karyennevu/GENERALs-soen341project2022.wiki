Acceptance Test for "Change Home Address" [#5](https://github.com/karyennevu/GENERALs-soen341project2022/issues/5)

Scenario: Customer edits their home address.

“Given that I am a customer of the website
And I want to change my home address on my profile,
When I open "My Account" page,
And I click on the "Addresses" button
And I click on the "Edit" button for my shipping address
Then I should be able to replace my current shipping address to my new home address."

-------------------------------------------------------------------------------

Acceptance Test for "Search Bar Feature" fixes [#9](https://github.com/karyennevu/GENERALs-soen341project2022/issues/9)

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

Acceptance Test for "Change Password as Admin" [#28](https://github.com/karyennevu/GENERALs-soen341project2022/issues/28)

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

Acceptance Test for "Change Ship From Address" [#30](https://github.com/karyennevu/GENERALs-soen341project2022/issues/30)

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

Acceptance Test for "Remove Products From The Cart" [#32](https://github.com/karyennevu/GENERALs-soen341project2022/issues/32)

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

Acceptance Test for "Remove User" [#29](https://github.com/karyennevu/GENERALs-soen341project2022/issues/29)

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

Acceptance Tests for "Seller post ads" [#39](https://github.com/karyennevu/GENERALs-soen341project2022/issues/39)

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

Acceptance Tests for "Seller edit ads" [#40](https://github.com/karyennevu/GENERALs-soen341project2022/issues/40)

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

Acceptance Test for "Automatic Confirmation Email Sent" [#47](https://github.com/karyennevu/GENERALs-soen341project2022/issues/47)

Scenario: Admin wants an automatic confirmation email to be sent to the customer and the seller after each purchase. (Success Case)

"Given that I am an admin of the website
And I want an automatic confirmation email to be sent to the customer and the seller after each purchase
When the customer adds a product to his cart
And fill all the information needed for shipping
And the payment is completed successfully
Then both the customer and the seller should receive a confirmation email."


Scenario: Admin wants an automatic confirmation email to be sent to the customer and the seller after each purchase. (Failure Case)

"Given that I am an admin of the website
And I want an automatic confirmation email to be sent to the customer and the seller after each purchase
When the customer adds a product to his cart
And fill all the information needed for shipping
And the payment is NOT completed successfully
Then the customer should receive an error message telling him to make the payment again."

-------------------------------------------------------------------------------

Acceptance Test for "Change user information as customer" [#7](https://github.com/karyennevu/GENERALs-soen341project2022/issues/7)

Scenario: Change Username/Email/Password as a customer. (Success Case)

“Given that I am a customer of the website
And I want to change my Username/Email/Password,
When I open "Account details" page,
And I replace my display name with a new one,
And I replace my email address with a new one,
And I type in my current password, a new password and I confirm my new password,
Then the system would display a message saying that my changes have been saved successfully."


Scenario: Change Email as a customer. (Failure Case #1)

“Given that I am a customer of the website
And I want to change my Username/Email/Password,
When I open "Account details" page,
And I replace my display name with a new one,
And I replace my email address with a new one,
And the new email is already associated with another account,
Then the system would display a message saying that my changes cannot be made, because the new email is already used."

-------------------------------------------------------------------------------

Acceptance Test for "Determining Product Quantity" [#31](https://github.com/karyennevu/GENERALs-soen341project2022/issues/31)

Scenario: Customer determines the quantity of the product to be purchased. (Success Case)

"Given that I am a customer of the website
And I want to determine the quantity of a product to be purchased
When I open the product page
And I press on "-" button
Then I should see the product's quantity decreased by one 
Or I press on "+" button
Then I should see the product's quantity increased by one."


Scenario: Customer determines the quantity of the product to be purchased. (Failure Case)

"Given that I am a customer of the website
And I want to determine the quantity of a product to be purchased
When I open the product page
And I press on "-" button
And The current quantity is 1
Then I should see the product's quantity at 1 not decreasing any more". 

-------------------------------------------------------------------------------

Acceptance Test for "Finding customer's email address" [#27](https://github.com/karyennevu/GENERALs-soen341project2022/issues/27)

Scenario: Finding customer's email address. (Success Case)

“Given that I am a seller of the website,
And I want to find a customer's email address,
When I open the "Orders" page,
And I click on the "Order details" of a specific order,
And I look at the customer's information,
Then I should be able to find the customer's email to contact them."




Scenario: Finding customer's email address. (Failure Case)

“Given that I am a seller of the website,
And I want to find a customer's email address,
When I open the "Orders" page,
And I search for a specific order using the order confirmation number,
And I enter the wrong confirmation number,
Then the page would display that there was no order with that confirmation number found."

-------------------------------------------------------------------------------

Acceptance Test for "Letting Customers use Valid Coupons" [#42](https://github.com/karyennevu/GENERALs-soen341project2022/issues/42)

Seller wants the customer to be able to add valid coupons (Success Case)

“Given that I am a seller using the website
And I want the valid coupons used by the customer to be applied
When the customer opens his cart
And he enters a valid coupon
And he presses on "Apply Coupon"
Then he should see a discount applied on his cart"



Seller wants the customer to be able to add valid coupons (Failure Case)

“Given that I am a seller using the website
And I want the valid coupons used by the customer to be applied
When the customer opens his cart
And he enters a non-valid coupon
And he presses on "Apply Coupon"
Then he should see a message saying "Coupon does not exist"."

-------------------------------------------------------------------------------

Acceptance Tests for "Ban ads" [#43](https://github.com/karyennevu/GENERALs-soen341project2022/issues/43)

As a customer, I want to be able to ban a displayed ad.

When ad is displayed
right click on the ad
select ban ad
select reason from the drop down menu

- Success Case:
The banned add will never be displayed again 

- Failure Case:
The banned add will be displayed again.

-------------------------------------------------------------------------------

Acceptance Tests for "Customer directed to product" [#41](https://github.com/karyennevu/GENERALs-soen341project2022/issues/41)

Scenario: Customer directed to product. 

"Given that I am a customer on the website
As a customer, I want to be directed to the product page when I click on the ad.

- Success Case:
When I click on the ad, I'll be directed to the product page.

- Failure Case:
When I click on the ad, noting happen or get directed to the wrong product.

-------------------------------------------------------------------------------

Acceptance Tests for "User seller account" [#75](https://github.com/karyennevu/GENERALs-soen341project2022/issues/75)

Scenario: 

"As an Admin, I want to see the status of an item modified by seller update in less than 5 seconds in my master product list."

- Using seller account:
log in to the content management system
select change a product status
set to "out of stock" using seller
save changes

- Using Admin account:
log in to the content management system "out of stock" appears on the product picture 5 seconds after change is made

-------------------------------------------------------------------------------

Acceptance Tests for "Using customer account" [#74](https://github.com/karyennevu/GENERALs-soen341project2022/issues/74)

Scenario: 

"As a customer, I want to be notified about change of the status of an item selected in my cart at the transaction."

-Using seller account:
select change a product status
set to "out of stock" using seller
save changes

-Using customer account:
"out of stock" appears on the product picture and the item should be inactive.

-------------------------------------------------------------------------------

Acceptance Tests for "Status of item" [#73](https://github.com/karyennevu/GENERALs-soen341project2022/issues/73)

Scenario:

"As a seller, I want the status of an item selected in a customer’s cart to be updated at transaction when I remove or modify that item in my inventory."

Acceptance test:
log in to the content management system
select change a product status
set to out of stock
save changes
status of the product if "out of stock" appears on the product picture.

-------------------------------------------------------------------------------

Acceptance Tests for "Updating a profile" [#72](https://github.com/karyennevu/GENERALs-soen341project2022/issues/72)

Scenario: 

"As an Admin, I want to be able to update my profile so that I can adjust my account privileges. "

Acceptance Test:
log in to the profile management system
view existing profile page
edit / update page
save changes
view modified profile page

-------------------------------------------------------------------------------

Acceptance Tests for "Updating a profile" [#71](https://github.com/karyennevu/GENERALs-soen341project2022/issues/71)

Scenario: 

"As a customer, I want to be able to update my profile so that I can adjust it to my consumption needs."

Acceptance Test:
log in to the profile management system
view existing profile page
edit / update page
save changes
view modified profile page

-------------------------------------------------------------------------------

Acceptance Tests for "Updating seller profile" [#70](https://github.com/karyennevu/GENERALs-soen341project2022/issues/70)

Scenario:

"As a seller, I want to be able to update my profile so that I can adjust it to my business."

Acceptance Test:
log in to the profile management system
view existing profile page
edit / update page
save changes
view modified profile page

