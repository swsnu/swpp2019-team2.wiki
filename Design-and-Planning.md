# Team 2 - Project Design and Planning

COSMOS (Cosmetic, with the Miracle of Search)

### Document Revision History
2019-10-18 Rev 1.0.0 Initial Version

## System Architecture

### Model

### View

### Service

### Deployment


## Design Details
### Frontend Design
### Backend Design
REST API structure


| Model      | API                         | GET                                                      | POST                   | PUT                                       | DELETE |
| ---------- | --------------------------- | -------------------------------------------------------- | ---------------------- | ----------------------------------------- | ------ |
| User       | /api/user                   | get all user information                                 | create user            | X                                         | X      |
|            | /api/user/:id               | get specific user                                        | X                      | update user                               | X      |
| SkinCare   | /api/cosmetics/skincare     | Get all skincare cosmetic information                    | X                      | X                                         | X      |
|            | /api/cosmetics/skincare/:id | Get specifit skincare cosmetic information               | X                      | X                                         | X      |
| Base       | /api/cosmetics/base         | Get all base cosmetic information                        | X                      | X                                         | X      |
|            | /api/cosmetics/base/:id     | Get specifit base cosmetic information                   | X                      | X                                         | X      |
| Blusher    | /api/cosmetics/blusher      | Get all blusher cosmetic information                     | X                      | X                                         | X      |
|            | /api/cosmetics/blusher/:id  | Get specifit blusher cosmetic information                | X                      | X                                         | X      |
| EyeShadow  | /api/cosmetics/shadow       | Get all eyeshadow cosmetic information                   | X                      | X                                         | X      |
|            | /api/cosmetics/shadow/:id   | Get specifit eyeshadow cosmetic information              | X                      | X                                         | X      |
| Lip        | /api/cosmetics/lip          | Get all lip cosmetic information                         | X                      | X                                         | X      |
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
| Budget Result      | make algorithm to find optimal combination | 2            | 2          | 3       | 유윤기                      |                   |
|                    |                                            |              |            |         |                             |                   |
|                    |                                            |              |            |         |                             |                   |
|                    |                                            |              |            |         |                             |                   |
|                    |                                            |              |            |         |                             |                   |
|                    |                                            |              |            |         |                             |                   |

## Testing Plan 