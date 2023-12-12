
# User Manual

## Overview

This application is a marketplace platform where users can list items for sale, search for items, and purchase them. Users can also bookmark items, view their profiles, and edit their profile information. It is hosted on Heroku and is available at [Heroku Link](https://arcane-cove-64648-0b1ea4948e0d.herokuapp.com/)

## Features

## User Registration and Login

Users can register and log in to the application. If a user isn't logged in, they will see the page below. To log in, simply press "Login" in the top right, log in with Google, and then the user will be logged in.  
<img width="949" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/212fe937-e1c1-4210-8771-56018133ce89">

## HomeScreen

The home screen displays suggested items for the user. If the user has bookmarked items, these will be displayed. If there are less than 4 bookmarked items, other items will be displayed to fill up the space. Below the Items for Sale, your items for sale will be listed. Click on any of the categories to pull up all of the items in that category. Click on any of the items to see more specific information on the items. 
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/1fb22ab4-404d-44b9-bbe9-3ab310c1f3e9)

## Navigation Bar

The Navigation Bar has a Deal Docks button that will take you to the home page, a search bar where you can search for items, a "Sell Item" button that takes you to list an item, a "Profile" button that takes you to the profile page, and a "Logout" button to sign out. 
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/7fbfa39f-7de0-4f21-941d-0d75ed133b1f)

## Search Page
The search page is the landing page when the search bar is used. Below is an image of the result for searching for "Teddy". You can show filters to filter the result based on category, price, bookmarked by you, and seller name.
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/162617f2-a7be-492a-9622-4899db25a42c)


## Item Page

Users can view details about an item by clicking on the item link from the search page or home screen. The item page displays the item's details and allows users to purchase the item if it has not been purchased yet.

### Unpurchased Item
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/ec9a534b-4482-4e56-94e0-b206e83188d8)

### Purchased Item
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/47aac5e2-8227-4d00-ab02-43f4c4e7630a)


## List Item Page
To list an item, you have to put a title, price, and image. You also have the optional entries of weight and dimensions. On this page, a seller will also see how much money the company will take from their listing price.

### Input Item Details

<img width="973" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/e94dd80e-c1ed-4627-b289-3954073bd137", style="display: block; margin-bottom: -10px"/>
<img src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/e94dd80e-c1ed-4627-b289-3954073bd137" alt="alt text" style="display: block; margin-bottom: -10px"/>
<img width="971" alt="image" src="https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/aa6453ed-69a5-4f90-a831-97396dc6cb9e">


### Input Item Images 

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
![image](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/98c5e45e-9bf2-447d-ba6d-d223298e9b55)


## Codebase

The codebase is written in Ruby on Rails and uses a PostgreSQL database. The front end is written in HAML and CSS. The application follows the MVC (Model-View-Controller) design pattern.

## Getting Started

To get started with the application, clone the repository and install the required gems using Bundler:

The application will be available at `http://localhost:3000`.

## Contributing

Contributions are welcome. Please fork the repository and create a pull request with your changes.

