# Goodburger
GoodBurger is a food ordering application designed for a proposed food truck dining option on the Downtown UTSA campus. The system provides an intuitive user interface that allows customers to sign in to their rewards account, browse menu items, and place pickup orders quickly and efficiently.
## Overview
GoodBurger was developed to streamline the food ordering process for both customers and restaurant staff. Customers can browse menu items, customize orders, track rewards points, and redeem rewards, while employees benefit from reduced time spent taking orders, allowing them to focus on food preparation and customer service.
## Features
* User authentication and account management
* Guest checkout option
* Menu browsing by category
* Item customization with add-ons
* Shopping cart functionality
* Pickup scheduling
* Rewards points system
* Rewards redemption for free menu items
* Poker-themed rewards minigame
## Technologies Used
**Frontend**
  * JavaFX
**Backend**
  * Java
**Tools**
  * Git
  * Github
  * Scene Builder
  * Maven
## Contributers
 * Anthony Lassiter
 * Fabricio Ocampo
 * Kristian Vega
 * Olivia de Luna
## Project Architecture
[View the UML diagram](docs/Goodburger_FinalUML.png)

The application follows an object-oriented architecture that separates user management, menu operations, ordering, rewards tracking, and game functionality into dedicated classes. Customers can sign in, register, or continue as guests before browsing the menu, managing their orders, and interacting with the rewards system.
## Application Functionality
Customers can:
* Sign in to an existing account
* Register a new rewards account
* Continue as a guest
* Browse menu items by category
* Customize menu items with available add-ons
* Add and remove items from their cart
* Schedule a pickup time during checkout
* Redeem points for free items such as fries, soda, or salad

The application also includes a poker minigame that allows users to gamble earned rewards points for a chance to increase their balance. Players may win additional points or lose the points they wager.
## Running the Application
On Windows: double-click `run-windows.bat` (requires Java 21; the app jar and JavaFX libraries are bundled in `windows-runtime/`).
On Linux: run `./run-linux.sh` (requires Java 21 and Maven; it builds the app automatically if the jar is missing).
## Test Credentials
You can test this application by creating your own user account or by using the following credentials:
  - User: test.test@gmail.com
  - Password: test1
## Project Structure
GoodBurger/  
├── data/  
│ ├── menu.csv  
│ ├── modifiers.csv  
│ ├── orders.csv  
│ └── users.csv  
├── docs/  
├── previews/  
├── src/  
│ └── main/  
│ ├── java/  
│ │ └── edu.utsa.cs3443.goodburger/  
│ │ ├── controller/  
│ │ ├── model/  
│ │ ├── view/  
│ │ ├── GoodBurgerApplication.java  
│ │ ├── Launcher.java  
│ │ └── package-info.java  
│ ├── rewards/  
│ └── resources/  
│ ├── edu.utsa.cs3443.goodburger/  
│ ├── images/  
│ ├── rewards.assets/  
│ └── styles/  
├── run-linux.sh  
├── run-windows.bat  
├── pom.xml  
└── README.md
 
 ## Directory Overview
* data/ - Application data files including users, menu items, order history, and item modifiers.
* controller/ - Handles user interactions and communication between the UI and business logic.
* model/ - Contains the application's core data structures and business logic.
* view/ - JavaFX user interface components and screens.
* resources/ - Application assets such as images, stylesheets, and configuration files.
* docs/ - UML diagrams and project documentation.
* previews/ - Screenshots and visual assets used in documentation.
## Known Issues
 * Payment processing is not currently implemented.
## Future Improvements
  * Payment gateway integration
  * Recommendation engine
  * Mobile application support
  * Real-time order tracking
  * Administrative dashboard for restaurant staff
  * Order history analytics
