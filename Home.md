# [&#x200B;](#)Project Wiki Home

Welcome to our Deal Dock's wiki! Here you'll find detailed documentation and updates into our development process for creating a robust online marketplace.

---

## [&#x200B;](#)Navigation
- [Home](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki)
- [SPRINT1Summary](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki/SPRINT1Summary)
- [SPRINT2Summary](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki/SPRINT2Summary)
- [SPRINT3Summary](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki/SPRINT3Summary)
- [MeetingMinutes](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki/MeetingMinutes)
- [UserManual](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/wiki/User-Manual)
- [Project Summary](#Project-Summary)
- [Application Structure](#Application-Structure)

---

## [&#x200B;](#)Project Summary

### [&#x200B;](#)Introduction
Welcome to our project, aimed at developing a robust online marketplace that competes with Craigslist and eBay. Our vision is to blend the user-friendly interface and business model of eBay.

---

## [&#x200B;](#)Goals and Features

#### [&#x200B;](#)For Buyers
- **User Interface**: Easy-to-navigate UI for hassle-free shopping.
- **Security and Trust**: Ensuring buyer confidence through a reliable transaction system.
- **Customer Support**: Comprehensive FAQ and reporting system for any issues.

#### [&#x200B;](#)For Sellers
- **Ease of Listing**: Simple process for posting customizable listings.
- **Secure Transactions**: Ensuring sellers receive their payments reliably.

#### [&#x200B;](#)Website Functionality and Flow
- **Home Page**: Users can choose to buy or sell items. 
- **Selling Process**: Options to create a listing with image, description, price, and tags.
- **Buying Process**: Search for items using various filters.
- **User Accounts**: Browsing without logging in is possible, but account creation is required for buying or selling.

#### [&#x200B;](#)Revenue Model
- **Advertising**: Selling advertising spaces.
- **Commission**: Taking a percentage from each sale.
- **Preferred Sellers Program**: Extra fee for sellers for prominent listing placements.

---

#### [&#x200B;](#)Lo-Fi Diagrams

### [&#x200B;](#)what our home page will look like:
![](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/71de154b-aa78-4ef6-9270-f0e7b25d9b1e)

### [&#x200B;](#)Visual representation of the buying process:
![](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/5cfd5ce4-6001-43ca-8cc0-27834405dfc9)

### [&#x200B;](#)Here's a sneak peek into the selling process:
![](https://github.com/uiowahjmjohnsonselt2023/SELT_Final_Project/assets/77951160/6fd898b0-1355-413c-8297-9b7133f5a533)

---

## [&#x200B;](#)Application Structure

### [&#x200B;](#)Ruby on Rails Framework Files
- `Gemfile` and `Gemfile.lock`
- `config/` - Configuration files including `routes.rb`
- `db/` - Database migrations and schema

### [&#x200B;](#)Application Code
- `app/`
  - `models/` - Data handling (e.g., `user.rb`, `item.rb`)
  - `views/` - HAML templates (e.g., `items/`, `users/`)
  - `controllers/` - Handling user requests (e.g., `items_controller.rb`)

### [&#x200B;](#)Assets
- `app/assets/` - JavaScripts, stylesheets, and images

### [&#x200B;](#)Testing and Features
- `spec/` - RSpec tests
- `features/` - Cucumber feature tests