# User Manual

## Overview

This application is a marketplace platform where users can list items for sale, search for items, and purchase them. Users can also bookmark items, view their profiles, and edit their profile information. It is hosted on Heroku and is available at [Heroku Link](https://arcane-cove-64648-0b1ea4948e0d.herokuapp.com/)

## Features

## User Registration and Login

Users can register and log in to the application. If a user isn't logged in, they will see the page below. To log in, simply press "Login" in the top right, log in with Google, and then the user will be logged in.  
<img width="949" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/212fe937-e1c1-4210-8771-56018133ce89">

## HomeScreen

The home screen displays suggested items for the user. If the user has bookmarked items, these will be displayed. If there are less than 4 bookmarked items, other items will be displayed to fill up the space.

## Item Page

Users can view details about an item by clicking on the item link from the search page or home screen. The item page displays the item's details and allows users to purchase the item if it has not been purchased yet.

### Purchased Item
<img width="587" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/99adf7d2-b533-4f12-b0c4-21608240d5c3">


## List Item Page
<img width="973" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/e94dd80e-c1ed-4627-b289-3954073bd137">
<img width="971" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/aa6453ed-69a5-4f90-a831-97396dc6cb9e">
<img width="593" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/479f8028-0f49-48fb-a2f7-47fa79c2852e">


## Profile Screen

Users can view and edit their profile information, including their addresses and payment methods. They can also view their items for sale, purchases, and bookmarks.

<img width="646" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/874ebbdb-6ff5-440a-90e0-cbe65aff5836">


## Edit Profile Screen

Users can add and delete addresses and payment methods from the edit profile screen. They can also view their purchases and the addresses associated with them.

### Adding Addresses and Payment Methods
<img width="639" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/b80c38ae-4ef0-4969-ba62-6fe34c285861">

### Deleting Addresses and Payment Methods
<img width="638" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/e6d54527-5c9e-46d4-8007-18bc0bdbcc2c">


## Bookmarking

Users can bookmark items from the item page. They can view their bookmarks from the profile screen and remove bookmarks from there as well.

## Checkout Page

Users can purchase items from the item page. They will be redirected to the checkout page where they can select a payment method and address for the purchase.

## Codebase

The codebase is written in Ruby on Rails and uses a PostgreSQL database. The front end is written in HAML and CSS. The application follows the MVC (Model-View-Controller) design pattern.

## Getting Started

To get started with the application, clone the repository and install the required gems using Bundler:

The application will be available at `http://localhost:3000`.

## Contributing

Contributions are welcome. Please fork the repository and create a pull request with your changes.

