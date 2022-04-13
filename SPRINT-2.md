### Cover Page           
    Website: E-COMMERCE APPLICATION
    Course: SOEN341 Section SB
    Professor: Dr. Joumana Dargham
    Group: GENERALs
    Members:
     Nelly Bozorgzad
     Ayman Chaoui
     Amir Cherif 
     Beshoi Emad  
     Maxx Freund
     Adly Khair      
     Craig Kogan       
     Karyenne Vuong

### Acceptance Test for "Change Home Address" #5
    Scenario: Customer edits their home address. (Success case)

    “Given that I am a customer of the website
    And I want to change my home address on my profile,
    When I open "My Account" page,
    And I click on the "Addresses" button
    And I click on the "Edit" button for my shipping address
    And I change my current home address to my new one,
    Then I should see a message displayed saying that the changes were made successfully."

### Acceptance Test for "Search Bar Feature" fixes #9

    Scenario: Customer searches for a product using the search bar
    “Given that I am a customer of the website
    And I want to find a specific product
    When I open a sotre page
    And I click on the search bar
    And enter a item
    And click on the search icon
    Then I should see the item that I searched for"


    Scenario: Customer edits their home address. (Failure case)

    “Given that I am a customer of the website
    And I want to change my home address on my profile,
    When I open "My Account" page,
    And I click on the "Addresses" button,
    And I click on the "Edit" button for my shipping address,
    And I change my current home address to my new one,
    And I enter the wrong postal code format,
    Then I should receive an error message saying that the postal code was not entered correctly and that I should re-enter it."

### Acceptance Test for "Wish List User Story"
    Scenario: Customer adds a product to the Wish list.
    “Given that I am a customer of the website
    And I want to add a product to my Wish list
    When I open the product page
    And I press on "Add to wish list" button
    And I go to my wish list
    Then I should see the product on my wish list"

_____________________________________________________________________________________________

### Sprint 1 to Sprint 2 Progress

    - We've imporved the format of our user stories to be listed as issues rather than a simple text file.
    - The user stories also are shorter in length and are achieveable goals for the current sprint.

    - The task breakdown is now based on the user stories rather than only our contributions to the GitHub.

    - Functioning core features of the website are implemented

    - There have been changes to the technologies we decided to use to implement our website:

_____________________________________________________________________________________________

### Generals, Sprint 2, Meeting 2

_Date and time: Wednesday, February 16th, 2022, 12:30_

Present: Nelly Bozorgzad, Amir Cherif, Beshoi Emad Adly Khair, Maxx Freund, Craig Kogan, Karyenne Vuong
Absent: Ayman Chaoui

Goal: Deciding which core features to implement for the website. 

Discussed possible website layouts. Decided the website should have browsing for items, managing profile (aisle and profile).

Team looked at sample websites to get ideas for our own.

Must make pull request for all code, discussion regarding code review.

Karyenne will accept pull requests for the GitHub.

All team members will submit some code (pull request on GitHub).

Discussed how to design website, Ayman explained website functionalities  to the team.

Issues on GitHub with be listed as user stories.

Reminder of task: need to make story points for tasks.

Karyenne and Beshoi will create issues for the user stories on the 2 features.

_____________________________________________________________________________________________

### Meeting 3

_Date and time: February 23rd 2022, 4:30PM_

Present: everyone

Goal: setting up the website, dividing the tasks.

adding a shop page to the website and a managing profile page.

(trending, women and sale) -> shop pages my account -> managing profile page Wishlist section

browsing sections, might add searching for next sprint.

profile managing: Wishlist

user points, who did which part, tasks, reasonings

Ayman will update the website, Craig will update the excel sheet for user stories.

giving points to each story as a team, discussing difficulty of each task. Discussing the reason for allocating the points.

Determining how much each user point is worth. Decided on 1 point = 20 minutes.

Chose to upload user stories and points as an excel file to the GitHub, will add reasonings as comments later on the GitHub.

acceptance test suites for user stories: not sure how to link the acceptance test, thinking of adding a text file that confirms if the test passed or not.

Under technology, decided to remove facebook login and add hostPapa and Wordpress.

_____________________________________________________________________________________________


|| User stories | Story points | 
| ----- | --------------- | --------------- | 
| | As a customer, I want to be able to change my home address, because I recently moved to a new house. | 3 |
| | As a customer, I want to be able to find groupings of items easily, because I don't want to search the entire catalogue of items on the website for one thing. | 8 |
| | As a customer, I want to be able to change my username, email and password, because I'm concerned about my previous information being compromised. | 2 |
| | As a customer, I want to be able to find items that fit my budget.  | 8 |
| | As a customer, I want to have a Wish list that have all my favorite items, because I want it to be easy to locate them later when it is the appropriate time to buy them. | 13 |
| | As a customer, I want to be able to change my home address, because I recently moved to a new house. | 5 |
| | As a customer, I want to be able to change my username, email and password, because I'm concerned about my previous information being compromised. | 3 |

Total story points for Sprint 2: 42
