# Team 2 - Project Design and Planning

COSMOS (Cosmetic, with the Miracle of Search)

### Document Revision History
2019-10-18 Rev 1.0.0 Initial Version

2019-11-16 Modified models

## System Architecture

### Model
![schema](https://user-images.githubusercontent.com/54801015/68979364-a8bb5580-0840-11ea-9716-76d14570e5e1.PNG)


### View

![image](https://user-images.githubusercontent.com/54849204/67094803-7c83c900-f1ef-11e9-9a88-aa45ac489d6f.png)

1. Sign in page (/login)
  - Let a user sign in with their account.
  - If click sign up button, navigate to questionnaire page

2. Questionnaire page (/signup)
  - Let a user create a new account
  - if the user clicks ‘sign up’ button, create a new account and navigate to sign in page.

3. Mypage(/mypage)
  - Show logined user’s information
  - If the user clicks a modification button, show popup that can change information.

4. Main page(/main)
  - Show each features’ button.
  - When user click feature button, redirect into each features’ page.

5. Searchtag page (/search)
 - Show possible category product tags.
 - When user selects a category, show sub-tags related to that category.
 - When user click search button with some sub-tag selected, show filtered products information on the page.
 - Show back button which redirect into main page.

6. BudgetSearch page (/budget)
 - Users can select a budget range with corresponding tags.
 - Show range input that adjusts a number of cosmetics.
 - Show the same tags that can be found at the tag-search page to specify categories.
 - When user click search button, show products filtered by category and budget on the page.
 - Show back button which redirect into main page.

7. Skin-tone analysis page (/skintone)
 - Users can upload a picture that best shows their skin color.
 - When a user upload a picture and press the submit button, ML will start analyzing the picture.
 - Analyzed result will show-up on the 8. result page.
 - Show back button which redirect into main page.

8. Skin-tone result page (/skintone/result)
 - Result analyzed on the page 7 will show-up.
 - Show recommendable cosmetic products according to the previous analysis.

9. Sale (/sale)
 - Shows sale information of several brands through a calendar.

### Service

#### User
  - getUsers() : bring all user information from backend
  - getUser(id) : bring specific user information from backend & make that user selectedUser
  - putUser(id) : change attributes of selected user (logged_in, tone,etc)

#### Product
  - getAllCosmetics() : bring all cosmetic information from backend
  - getCosmetic(id) : bring specific cosmetic information

### Deployment


## Design Details
### Frontend
#### Frontend Design
#### Frontend Components

##### Search Tag
- click_{category}()
  - category : {facetag, skintag, liptag}
  - When click button, show subtag related to selected category.
 
- handleClick_{subCategory}()
  - subCategory : {dry, oily, tone1, tone2, high, medium, low}
  - save wanted option to search

- Search()
  - Show result corresponding to saved option

##### Login
- loginhandler()
  - check if id & pw equal user information in DB, and if valid, let the user login else, show alert message.

##### MainPage
- logouthandler()
  - let the user logout, and redirect into main page. 

- {feature}handler()
  - feature : {search, budget, sale, tone, sale, mypage}
  - redirect into feature page.

##### BudgetSearch
- logouthandler()
  - let the user logout, and redirect into main page. 

- mypagehandler()
  - let the user redirect to mypage.

- set_itemnum(event)
  - set the number of items for budget search.

- setbudget()
  - when the user chooses the budget range, the budget range will be stored in the current state.

- confirmHandler()
  - when the user press the confirm button with no specific budget range, alert will pop up.
  - when the user press the confirm button with specific budget rage & search tag, call handleClick()

- handleClick()
  - show results that match given budget range and number of items 

- menuHandler()
  - when the user presses 'back to main menu' button, this function will redirect to main page.

##### SkinTone
- logoutHandler()
  - let the user logout, and redirect into main page. 

- mypageHandler()
  - let the user redirect to mypage.

- fileinputHandler()
  - save the url for the file input from the user. This file will be used for tone analysis.

- submitHandler(event)
  - send the file to backed & run ML.
  - if there are no file, show an alert.

### Backend Design
REST API structure


| Model      | API                         | GET                                                      | POST                   | PUT                                       | DELETE |
| ---------- | --------------------------- | -------------------------------------------------------- | ---------------------- | ----------------------------------------- | ------ |
| User       | /api/signin/                   | X                       | Sign in (Log in)           | X                                         | X      |
|            | /api/signup/             | X                                       | Sign up (new account)                      | update user information                            | X      |
| SkinCare   | /api/cosmetics/skincare     | Get all skincare cosmetic information                    | X                      | X                                         | X      |
|            | /api/cosmetics/skincare/:id | Get specifit skincare cosmetic information               | X                      | X                                         | X      |
| Base       | /api/cosmetics/base         | Get all base cosmetic information                        | X                      | X                                         | X      |
|            | /api/cosmetics/base/:id     | Get specifit base cosmetic information                   | X                      | X                                         | X      |
| Blusher    | /api/cosmetics/blusher      | Get all blusher cosmetic information                     | X                      | X                                         | X      |
|            | /api/cosmetics/blusher/:id  | Get specifit blusher cosmetic information                | X                      | X                                         | X      |
| EyeShadow  | /api/cosmetics/shadow       | Get all eyeshadow cosmetic information                   | X                      | X                                         | X      |
|            | /api/cosmetics/shadow/:id   | Get specifit eyeshadow cosmetic information              | X                      | X                                         | X      |
| Lip        | /api/cosmetics/lip/${searchResult}          | Get a list of filtered lip cosmetics     | X                      | X                                         | X      |
|            | /api/cosmetics/lip/:id      | Get specifit lip cosmetic information                    | X                      | X                                         | X      |
| Liner      | /api/cosmetics/liner        | Get all eyeliner cosmetic information                    | X                      | X                                         | X      |
|            | /api/cosmetics/liner/:id    | Get specifit eyeliner cosmetic information               | X                      | X                                         | X      |
| Mascara    | /api/cosmetics/mascara      | Get all mascara cosmetic information                     | X                      | X                                         | X      |
|            | /api/cosmetics/mascara/:id  | Get specifit mascara cosmetic information                | X                      | X                                         | X      |
| Eyebrow    | /api/cosmetics/eyebrow      | Get all Eyebrow cosmetic information                     | X                      | X                                         | X      |
|            | /api/cosmetics/eyebrow/:id  | Get specifit eyebrow cosmetic information                | X                      | X                                         | X      |
| ColorRange | /api/color                  | Get all color range information                          | X                      | X                                         | X      |
|            | /api/color/:name            | Get specific color range information                     | X                      | X                                         | X      |
| Brand      | /api/brand                  | Get all brand information include sale information       | X                      | X                                         | X      |
|            | /api/brand/:name            | Get spectacle brand information include sale information | Update Brand Attronite | Update sale information in specific brand | X      |


## Implementation Plan

Design 

| Page               | Feature / Task                             | Difficulties | Time(days) | Sprints | Assignee                    | Challenge         |
| ------------------ | ------------------------------------------ | ------------ | ---------- | ------- | --------------------------- | ----------------- |
| Sign in            | authorization check                        | 2            | 1          | 4       | 유윤기                      |                   |
|                    | sign in format                             | 1            | 1          | 2       | 최다슬                      |                   |
| select feature     | main page format & redirect                | 1            | 1          | 2       | 최다슬                      |                   |
| search tag         | show tags                                  | 1            | 1          | 2       | 이상목                      |                   |
| search result      | show search result                         | 2            | 2          | 3       | 이상목                      |                   |
| Crawling           | get cosmetic information from web          | 2            | 3          | 3       | 조애리                      |                   |
| Budget             | set budget & product quantity              | 1            | 1          | 3       | 최다슬                      |                   |
| Skin tone analysis | implement Machine Learning                 | 3            | 14         | 4       | 이상목,최다슬,조애리,유윤기 | use ML api        |
|                    | result page display                        | 1            | 1          | 4       | 이상목                      |                   |
|                    | photo upload format display                | 1            | 1          | 3       | 최다슬                      |                   |
| Sale               | calendar api & display                     | 2            | 2          | 4       | 조애리                      | find calendar api |
| My Page            | user information display                   | 1            | 1          | 4       | 유윤기                      |                   |
|                    | Pop-up:modification                        | 1            | 1          | 4       | 유윤기                      |                   |
| Questionnaire      | make format                                | 1            | 1          | 4       | 최다슬                      |                   |
| CSS                | make things prettier                       | 2            | 14         | 2-6     | 이상목,최다슬,조애리,유윤기 | find CSS library  |
| Sign up            | make new user according to questionnaire   | 2            | 2          | 4       | 조애리                      |                   |
| Budget Result      | make algorithm to find optimal combination | 2            | 2          | 3       | 유윤기                      

## Testing Plan 

#### Unit Test
All components and modules are going to be tested. These tests should reach 90% coverage.

React: Jest & Enzyme
Django: Python unit test

#### Functional Test
All APIs are going to be tested. We are going to use calendar and Machine Learning API, so we will test these thoroughly. 

React: Jest & Enzyme
Django: Python 

#### Integration Test
Travis CI