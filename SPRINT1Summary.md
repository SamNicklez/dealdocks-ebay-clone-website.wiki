# SPRINT1 Summary

## Minimum Viable Product

- Here is the link to our deployed Minimum Viable Product for Sprint 1: [Heroku Link](https://vast-basin-96640-5beb05baa773.herokuapp.com/)
- Test login information is as follows: **Username:** mainuser, **Password:** password
- Code coverage: [Coverage Report](https://htmlpreview.github.io/?https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/blob/main/coverage/index.html#_AllFiles)
- Link to raw html coverage [Here](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/blob/main/coverage/index.html#_AllFiles)

#### Description
Within this sprint, we successfully implemented essential features for navigation, user access, content visibility, and more (as detailed in our [Summary of Iteration](#summary-of-iteration)). While some features remain in development, such as the dedicated pages for selling items, we believe we have a solid foundation going into Sprint2.

# Sprint 1 Summary Navigation

- [Home](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki)
- [Minimum Viable Product (MVP)](#minimum-viable-product)
- [Summary of Iteration](#summary-of-iteration)
  - [Completed Features](#completion-of-selected-features)
  - [Non-completed Features](#non-completed-features-for-sprint1)
  - [Problems or Issues Encountered](#problems-or-issues-encountered)
  - [Actions for Future Mitigation](#actions-for-future-mitigation)
- [UI/Storyboard Sketches](#uistoryboard-sketches)

## Summary of Iteration

### Completion of Selected Features

- **Access and navigate the platform** - Users can navigate through the various sections and features of the platform.
- **User Profile Access** - Users can access and view their profile information.
- **Persistent Navigation Bar** - A navigation bar is present consistently across different pages for easy access to various sections.
- **View the Home Screen** - Users are able to view the main dashboard or home screen upon login.
- **View an Item Page** - Users can view details of individual items on their own dedicated pages.
- **Login Access** - Users can log in to the platform.
- **User Profile Screen** - A detailed user profile screen is available to view profile details.
- **View Item Title** - Titles of items are visible and provide a brief description of the items.
- **Suggested Items Visible** - Users can see suggestions for items, potentially based on their preferences or browsing history.

### Non-completed Features for Sprint1
- **Sell an Item Page** - Sellers have a dedicated page to list items they wish to sell.
- **Sell Items** - Functionality for users to sell their items is implemented and operational.
- **Selling an Item Page** - Sellers can manage their sales through a specialized page for selling items.

### Problems or Issues Encountered

- **Unix line separator error**: Error between our windows environment and WSL that would change the line separator values depending on the machine which lead to all the files being changed every time we committed code. Since we didn't want this it took extra effort to revert the changes and make sure everyone is using the correct line separator in settings (both GitHub and RubyMine)
- **User stories**: We did not know how specific the user stories should be written so it took extra time to discuss what stories to pick and write down
- **Planning Meetings**: Getting a consistent meeting time to plan was difficult, and when we did meet the agenda was fairly flexible so sometimes key issues did not get resolved
- **Did not finish all features we wanted**: We underestimated how long it would take to get the scaffolding (MVC architecture) set up and working so there are a couple of user stories that are still in development and didn't get fully finished by the sprint deadline.

### Actions for Future Mitigation

- **Make sure every single developers environment is the same**: By doublechecking line separators, ruby version, gem versions, etc, we can mitigate any future issues that are related to the environment so we have more time to focus on testing and coding
- **Schedule a consistent meeting time with a strict agenda**: In the future we will have more detailed topics to discuss so that our meetings are more productive when we do meet. We also figured out a consistent time to meet 3 times a week so that we are communicating more

## UI/Storyboard Sketches

### Home Screen Sketch
![MicrosoftTeams-image (4)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/71de154b-aa78-4ef6-9270-f0e7b25d9b1e)

### User Profile Page Sketch
![MicrosoftTeams-image (5)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/5cfd5ce4-6001-43ca-8cc0-27834405dfc9)

### Sell Item Page Sketch
![MicrosoftTeams-image (6)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/6fd898b0-1355-413c-8297-9b7133f5a533)

### Detailed Item View Page Sketch
![MicrosoftTeams-image (7)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/ec47e771-010d-4648-b640-8f779bd9e970)

### Cart Page Sketch
![MicrosoftTeams-image (9)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/3afc95c7-4a6b-4900-bedd-57f11ab19a5d)

### Checkout Page Sketch
![MicrosoftTeams-image (10)](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/3301d843-0a8c-4672-a50b-4a6155dcd63c)

