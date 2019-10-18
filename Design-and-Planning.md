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

## Testing Plan 