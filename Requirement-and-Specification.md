# Team 2 - Project Requirement and Specification

COSMOS (Cosmetic, with the Miracle of Search)

### Document Revision History
2019-10-05 Rev 1.0.0 Initial Version

## Project Abstract
Our Project **“Cosmetic, with the Miracle Of Search”,COSMOS**, is a platform that enhances consumer convenience when purchasing cosmetics. There are wide range of products from different brands for the same product type of cosmetics (e.g. Foundation, Lipstick.) So, people must compare lot of things such as brands, colors, prices, and so on to buy only one. This process takes more time than people think. With **COSMOS**, we try to reduce the inconvenience like this.

More specifically, we will offer a variety of tagging capabilities. By selecting tags for features and prices while searching, you can only see products that meet your criteria, and you can set multiple criteria. In addition to various tag search, we provide a detailed function called Budget Shopping, which provides a purchase option that does not exceed a set budget when purchasing multiple products. Also, when personalize user’s account setting, user must enter their information, but for skin undertones, we will use Machine Learning to help analyze skin undertone automatically, even if you don't know the tone. Lastly, the sales information of various brands is provided at a glance in one calendar.

These features will help consumers to spend their time and budget smart and efficiently when choosing among countless cosmetics

## Customer
Every person who are going to purchase cosmetic products can be our potential customer. Customer who wants to find out which product with desired properties is available, who wants to buy cosmetics under limited budget, who doesn’t have enough understanding about own skin tone might find our app useful.

## Competitive Landscape
Currently, there are many cosmetics-related applications in the application market, such as cosmetics reviews and recommendations. However, not many people know exactly what cosmetic products are suitable for them.  This project was designed to find cosmetics that really suit them by analyzing skin tone in all directions, including tone and coverage, rather than cosmetics recommended by others.

When users upload a photo, they can analyze the skin condition using Machine Learning and the user can purchase cosmetics suitable for his or her skin condition.

There is also a budget shopping service that combines cosmetics within a certain budget. In the end, users will be given a comprehensive recommendation for cosmetics that suit them and cosmetics that they can buy. The complex functions of our project are the competitiveness of the market.


![image](https://user-images.githubusercontent.com/37105201/66252695-70345080-e799-11e9-992c-eec7e1855afe.png)

- 화해 : it provides ranking for each category of cosmetics based on evaluation of users

![image](https://user-images.githubusercontent.com/37105201/66252702-80e4c680-e799-11e9-986e-30b9d52de514.png)
![image](https://user-images.githubusercontent.com/37105201/66252703-8215f380-e799-11e9-9b33-c3376377c62a.png)
- 글로우픽 : it also provides ranking based on evaluation of users, and shopping feature. But shopping only provide sorting by one tag

## User Stories
### Search by tags [Sprint 2]
- Actors : Every customer
- Preconditions : The customer must be a registered user and logged in.
- Triggers: User hits *① Tag-Search* Tab located on the left sidebar.
- Scenarios
  1. The page shows three categories: [Skin], [Face], [Lip/Chick/Eye].
  1. Under each category are corresponding fields. (e.g. Categories such as 1) Skin types, 2) Skin tone, 3) Coverage are under [Face] field.)
  1. Under each field are subdivided search tags for cosmetic products. (e.g. Three tags 1) High, 2) Medium, 3) Low are under ‘Coverage’ field which belongs to [Face] category.
- Exceptions: http request fails to bring appropriate existing products data due to internet connection problem
- Acceptance tests:
  1. No Tag
     - Given the user didn’t choose any of the tags
     - When the user clicks the *Find Products* button
     - Then the user should see an alert with a message *Please choose at least one search tag*
   1. One Tag 
      - Given the user chose *Medium* tag under *Coverage* field under *Face* category
      - When the user clicks the *Find Products* button
      - Then the user should see the list of every facial cosmetic that has medium face coverage

   1. Two Tags Under Same Category
      - Given the user chose two different tags under same category as ‘Medium’ tag under ‘Coverage’ field under ‘Face’ category, and ‘HERA’ tag under ‘Brand’ field under ‘Face’ category at the same time
      - When the user clicks the “Find Products” button
      - Then the user should see the list of every facial cosmetic made by HERA that has medium face coverage
  
  1. Two Tags Under Different Category
      - Given the user chose two different tags under two different categories like *Medium* tag under *Coverage* field under *Face* category, and *HERA* tag under *Brand* field under *Skin* category at the same time
      - When the user clicks the *Find Products* button
      - Then the user should see the list of every facial cosmetic of all brands that has medium face coverage and every skin cosmetic made by HERA respectively
  3. Sibling Tag
      - Given the user chose a specific tag of any kind
      - When the user clicks a sibling tag (a tag that is under same filed, same category as chosen tag)
      - Then the user should see the sibling tag is chosen and the choice of initially-chosen-tag is cancelled
  4. Detail 
      - Given the user hit the *Find Products* button and is seeing the list of cosmetics
      - When the user clicks a specific item of the list
      - Then the user should see the detailed information such as name, brand, price about the item
  5. Reset by Change of Page
      - Given the user hit the *Find Products* button and is having the list of cosmetics
      - When the user hits other tabs located on the left sidebar and comes back to search-page by hitting *① Tag-Search Tab* 
      - Then the user should see the choices made by the user is not remembered and all the tags and product list are reset to none.

### Budget Shopping [Sprint 3]
- Actors: customer
- Preconditions: The customer must buy cosmetics in limited budget.
- Triggers: User hits *Budget-shopping* Tab located on the left sidebar
- Scenarios
  1. The page shows three features:<br>
  [Cosmetics Quantity Range], [Budget Range],[Detail Searching Tag]<p>
   - [Quantity of Cosmetics] <br>
   feature has its corresponding fields and Select a quantity of cosmetics between 2 and 5 using adjustable range bars instead an input.<p>
   - [Budget Range] <br>feature also has its corresponding fields and user's budget can be set from 0 to 150,000 using adjustable range bars. These two features increase readability and convenience by using mouse wheel settings, not directly inputting from the keyboard. <p>
   - [Detail Searching Tag] <br> There are three categories [Skin], [Face], [Lip/Chick/Eye] that are similar to regular searches that allow users to efficiently get the kind of cosmetics they want. Cosmetics are combined within the chosen category, which can boost both speed and accuracy.
  2. Under each category are corresponding fields. (e.g. Categories such as 1) Skin types, 2) Skin tone, 3) Coverage are under [Face] field.)
  3. Under each field are subdivided search tags for cosmetic products. (e.g. Three tags 1) High, 2) Medium, 3) Low are under ‘Coverage’ field which belongs to [Face] category.
- Exceptions : 
   1. When using too little budget wants too many cosmetic products combined, the result may be inappropriate for the user's needs.
    1. If users try to combine cosmetics without setting the budget range (default 0) the result will not be available(nothing).

- Acceptance tests
  1. No Setting (Default)
      - Given the user didn’t setting any of the features.
      - When the user clicks the “Combine cosmetics” button
      - Then the user should see an alert with a message “Please set the budget range”

  1. Set Budget Range Only ( - 20,000 )
      - Given the user set the ‘Budget Range’ to 20,000 using mouse scroll of drag
      - When the user clicks the “Combine cosmetics” button
      - Then the user should see the five recommended combinations of two cosmetics for less than 20,000 won. 

  1. Set Quantity of Cosmetics Only ( -3 )
      - Given the user set the ‘Quantity of Cosmetics’ to 3 using mouse scroll or drag.
      - When the user clicks the “Combine cosmetics” button
      - Then the user should see an alert with a message “Please set the budget range”

   1. Set Quantity of Cosmetics(-5) and Budget Range( -50,000 )
      - Given the user set the ‘Quantity of Cosmetics’ to 5 using mouse scroll.
      - Given the user set the ‘Budget Range’ to 50,000 using mouse scroll.
      - Given the user chose ‘Medium’ tag under ‘Coverage’ field under ‘Face’ category
      - When the user clicks the “Combine cosmetics” button
      - Then the user should see the five recommended combinations  of five cosmetics for less than of five cosmetics for less than 50,000 won.
  1. Set Quantity of Cosmetics(-5), Budget Range(-50,000) and one detail tag(-Face)
      - Given the user set the ‘Quantity of Cosmetics’ to 5 using mouse scroll.
      - Given the user set the ‘Budget Range’ to 50,000 using mouse scroll.
      - Given the user chose ‘Medium’ tag under ‘Coverage’ field under ‘Face’ category
      - When the user clicks the “Combine cosmetics” button
      - Then the user should see the five recommended combinations of five cosmetics for less than 50,000 won. And it is face cosmetics with medium coverage 
  1. Set Quantity of Cosmetics(-5), Budget Range(-50,000) and two detail tag(-Face/skin)
     - Given the user set the ‘Quantity of Cosmetics’ to 5 using mouse scroll.
     - Given the user set the ‘Budget Range’ to 50,000 using mouse scroll.
     - Given the user chose ‘Medium’ tag under ‘Coverage’ field under ‘Face’ and ‘Skin’ category
     - When the user clicks the “Combine cosmetics” button
     - Then the user should see the five recommended combinations of five cosmetics for less than 50,000 won. And it is face cosmetics with medium coverage and skin cosmetics.
  1. Detail 
     - When the user clicks a ‘Setting Clear’ button, ‘Quantity of Cosmetics’,  ‘Budget Range’ and detail tag will set to default. 
     - When the user clicks a specific item of the list, then the user should see the detailed information such as name, brand, price about the item.

    1. Reset by Change of Page
       - Given the user hit the “Quantity of Cosmetics” button and is having the combination list of cosmetics
        - When the user hits other tabs located on the left sidebar and comes back to search-page by hitting “Budget Shopping” Tab 
        - Then the user should see the all settings are reset to default and combination cosmetic list is none.

### Skin Undertone analysis using ML [Sprint 4]
- Actors: Customers who are new to cosmetics or who became curious about their real skin tones. They would want to figure it out through this feature in order to buy the right shade for certain base products
- Preconditions: The customer must be registered and logged in. 
- Triggers: The customer picks “skin undertone” Tab located in the left side menu-bar
- Scenarios:
   1. The page requires the user to select a picture with their face from his/her gallery. If they do not have a picture, they can take it with their camera by pressing camera button in the below. 
    1. When they pick their picture and press submit button, ML will start to figure out their skin tone (through getting (r,g,b) level of their skin)
    1. When the process is finished, the result page will show up and show the customer the his/her shade in the scale 19 to 23. (This is the shade numbers that Korean cosmetics have in their base makeups)
- Exceptions: When the picture is too bright/dark to be analyzed, the result would not be reliable. 
- Acceptance tests:
  1. No picture
     - Given that the user did not submit any picture and pressed submit button
     - Alert message “Please submit a picture with your face” will show up on their screen
  1. Picture submitted
     - Given that the user submitted a picture with their face (recognizable)
     - During the ML process, the screen with “Calculating…Please wait” comment will show up
     - When the ML process is done, user should get a result page with level of their skin tone.

### Cosmetic Shop Sale-information [Sprint 5]
- Actors: Customers Who want to find products currently on discount in one page.
- Preconditions : The customer must be a registered user and their information, then logged in.
- Triggers : User clicks “④ Sale-Info” Tab located on the left side-bar.
- Scenarios
  1. Show modal which show calendar of a month.
  1. On the modal, user can select which brand to show sale info.
  1. When user click one information on the calendar, app redirect into web page about that sale. 
  1. User can click close button in the upper-right side of modal.
- Exceptions: When Internet is not connected, user cannot redirect into web page
- Acceptance tests
  1. Click Sale Information Button
      - When user click sale information category on the sidebar.
      - Given the user didn’t choose any of the brand
      - Then the user can see sale information from every brand.
  1. User select specific brand
      - Given the user select one specific brand 
      - On the calendar, user can see sale information only about that brand
  1. User click a sale information
      - Given the user click an information from calendar 
      - App redirect to web page that shows the sale information

## Sketch

![image](https://user-images.githubusercontent.com/37105201/66252741-f0f34c80-e799-11e9-9c00-ea7b00bd1728.png)

