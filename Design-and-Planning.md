# Team 2 - Project Design and Planning

COSMOS (Cosmetic, with the Miracle of Search)

### Document Revision History

2019-10-18 Rev 1.0.0 Initial Version

2019-11-16 Modified models

## System Architecture

### Model

<img width="760" alt="스크린샷 2019-12-17 오후 9 07 03" src="https://user-images.githubusercontent.com/54801015/70994413-881d3e80-2111-11ea-8241-c4a7d64fc323.png">


### View

![brd](https://user-images.githubusercontent.com/54849204/70985275-39ff3f80-20ff-11ea-995b-7e51c58fe876.png)

1. Sign in page (/login)
   - Let a user sign in with their account.
   - If click sign up button, navigate to search page

2. Sign up page (/signup)
   - Let a user create a new account
   - if the user clicks ‘sign up’ button, create a new account and navigate to search page.

3. Search tag page (/search)

   - Show possible category product tags.
   - When user selects a category, show sub-tags related to that category.
   - When user click search button with some sub-tag selected, show filtered products information on the page.
   - Provide '나만의 상점' feature, which shows items that correspond to user's preference settings in mypage.

4. Budget Search page (/budget)

   - Users can select a budget range with corresponding tags.
   - Show range input that adjusts a number of cosmetics.
   - Show the same tags that can be found at the tag-search page to specify categories.
   - When user click search button, show products filtered by category and budget on the page.

5. Skin-tone analysis page (/skintone)

   - Users can upload a picture that best shows their skin color.
   - Users can also take pictures with their webcam.
   - When a user upload a picture and press the submit button, ML will start analyzing the picture.
   - Analyzed result will show-up on the result page.

6. Skin-tone result page (/skintone/result)

   - Result analyzed will show-up.
   - Show recommendable cosmetic products according to the previous analysis.

7. Sale (/sale)

   - Shows sale information of several brands through a calendar.

8. Mypage (/mypage)
   - Shows Personal Information
   - Select Color/Skin Color/Brand preferations

### Service

#### User

  - getUser(user) : bring specific user basic information from backend (username, password, email)
  - getUser2(user) : bring specific user additional information from backend (prefer color, prefer base, etc)
  - putUser(preferColor, preferBase, preferBrand) : change attributes of selected user (prefer color, prefer brand,etc)
  - authStart() : one of login processes, set error and loading attribute when starting login
  - authSuccess() : one of login processes, set error to null, loading to false and receive the token if login successed
  - authFail() : one of login processes, set loading to false and receive the error if login failed
  - authLogin(username, password) : submit user information like username, password for sign in
  - logout() : remove elements from local storage for logout
  - authSignup(username, email, password) : submit user information like username, password, email for sign up
  - authCheckState() : for confirm whether the user signed in on each page

#### ML

  - sendImage(image) : send username and image to make a new object 
  - runAnalysis(userID) : send username to backend and choose latest object and implement tone analysis. At the last bring the response dict from backend
  - getAnalysisResult() : bring the tone analysis result from backend


#### Product

  - getManyProducts(url1, url2, url3, url4, url5) : bring specific cosmetic information from budget search
  - getProducts(searchQuery) : bring specific cosmetic information

### Deployment


## Design Details

### Frontend

#### Frontend Design

#### Frontend Components

##### Search Tag

- myStoreHandler()
  - when Click button, check login & myInfo state and show result based on user preference
- search()
  - check all checkbox option and send request
  - Show result corresponding to saved option
- onResize(), onScroll()
  - Change selection-category area size and position for fixed position of search category
- getCategory(id)
  - Id: one of cheek, lip, base
  - return selection-category component corresponding to id(option)
  - return different structure by category structure

##### Login

- loginhandler()
  - check if id & pw equal user information in DB, and if valid, let the user login else, show alert message.

##### MyPage

- confirmHandler()
  - save modified user information
- changeBrand()
  - check changebrand event called, and save info in local storage

##### Header

- logout()
  - let the user logout, and redirect into main page if user is in page which needs login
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

- handleChange()
  - handle changes of budget range selection

- handleReset()
  - reset the list of product combinations so that page can be cleared 

- findUrl()
  - generate url with chosen product tags and send the url as a parameter for axios function

- menuHandler()
  - when the user presses 'back to main menu' button, this function will redirect to main page.

##### SkinTone

- capture() & saveImage()
  - capture the webcam, and let the user save the image locally

- fileinputHandler()
  - save the url for the file input from the user. This url will be used to show the preview of the picture.

- submitHandler(event)
  - send the file & user nickname to backed and run analysis.
  - if there are no file, show an alert.

- runAnalysis(nickname)
  - run the analysis on the file that corresponds to the user nickname.

##### Sale Information

- handleChange()
  - let the user select a brand of which the user wants to find sale(event) information through dropdown menu

- onSelectEvent()
  - show corresponding information about specific brand through modal popup when user click label on the calendar

### Backend Design

REST API structure


| Model | API                         | GET                                       | POST                       | PUT                                                   | DELETE |
| ----- | --------------------------- | ----------------------------------------- | -------------------------- | ----------------------------------------------------- | ------ |
| User  | /api/signin/                | X                                         | Sign in (Log in)           | X                                                     | X      |
|       | /api/signup/                | X                                         | Sign up (new account)      | update user information                               | X      |
|       | /api/signout/               | Sign out (Log out)                        | X                          | X                                                     | X      |
|       | /api/token/                 | Ensure csrf token                         | X                          | X                                                     | X      |
| Base  | /api/cosmetics/base/:query  | Get specifit base cosmetic information    | X                          | X                                                     | X      |
| Cheek | /api/cosmetics/cheek/:query | Get specifit blusher cosmetic information | X                          | X                                                     | X      |
| Lip   | /api/cosmetics/lip/:query   | Get specifit lip cosmetic information     | X                          | X                                                     | X      |
| ML    | /api/ml/                    | X                                         | Save ML Info (UserID, pic) | Calculate ML Value, get product recommendation result | X      |
|       |                             |                                           |                            |                                                       |        |



## Implementation Plan

Design 

| Page               | Feature / Task                           | Difficulties | Time(days) | Sprints | Assignee                    | Challenge         |
| ------------------ | ---------------------------------------- | ------------ | ---------- | ------- | --------------------------- | ----------------- |
| Sign in            | authorization check                      | 2            | 1          | 4       | 유윤기                      |                   |
|                    | sign in format                           | 1            | 1          | 2       | 최다슬                      |                   |
| select feature     | main page format & redirect              | 1            | 1          | 2       | 최다슬                      |                   |
| search tag         | show tags                                | 1            | 1          | 2       | 이상목                      |                   |
| search result      | show search result                       | 2            | 2          | 3       | 이상목                      |                   |
| Crawling           | get cosmetic information from web        | 2            | 3          | 3       | 조애리                      |                   |
| Budget             | set budget & product quantity            | 1            | 1          | 3       | 최다슬                      |                   |
| Skin tone analysis | implement Machine Learning               | 3            | 14         | 4       | 이상목,최다슬,조애리,유윤기 | use ML api        |
|                    | result page display                      | 1            | 1          | 4       | 이상목                      |                   |
|                    | photo upload format display              | 1            | 1          | 3       | 최다슬                      |                   |
| Sale               | calendar api & display                   | 2            | 2          | 4       | 조애리                      | find calendar api |
| My Page            | user information display                 | 1            | 1          | 4       | 유윤기                      |                   |
|                    | Pop-up:modification                      | 1            | 1          | 4       | 유윤기                      |                   |
| Questionnaire      | make format                              | 1            | 1          | 4       | 최다슬                      |                   |
| CSS                | make things prettier                     | 2            | 14         | 2-6     | 이상목,최다슬,조애리,유윤기 | find CSS library  |
| Sign up            | make new user according to questionnaire | 2            | 2          | 4       | 조애리                      |                   |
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

