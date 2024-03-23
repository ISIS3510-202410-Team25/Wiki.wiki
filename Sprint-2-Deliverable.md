# Business questions (BQs).
List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary).
The implemented BQ should be part of the list you made for the Sprint 1 deliverable.

We implemented an analytics in which we can see how many times the user logs in, and when they enter the application this helps us solve the following Business Questions.

As well as three features, the orders view feature, login and authentication , and promotions feature. 

1. **Authentication success rate: Type 2**: How many users trying to authenticate are successful? Type 2. This provides information about the user experience during the login process.

3. **App Usage Patterns: Type 1**: How often do users log into the app and when do they log in? This can help identify busiest times and peak usage times.

4. **Identification of technical problems: Type 1**: Are there recurring errors during the registration or login process? Identifying and resolving these technical issues can improve user retention and customer satisfaction.

Certainly! Let's break down the classification for each business question:

**Orders View:**

1. **User Engagement and Satisfaction (Type 2: User Experience):**
   - "Are users more likely to revisit the app after viewing their order history, and does this lead to increased retention rates?" This question focuses on the user experience aspect by assessing how the feature of viewing order history impacts user engagement and retention. It directly relates to the user's satisfaction and interaction with the app's functionality.
   - "How many clicks are needed to redeem a coupon?" While this question seems related to coupon redemption, it's also crucial for the user experience of the Orders View feature. It examines the usability and efficiency of the feature, which falls under user experience.

2. **Orders Rate (Type 3: Features and Type 1: App telemetry ):**
   - "What is the rate of orders rate in relation to orders bought?" This question directly pertains to the functionality and performance of the Orders View feature. It aims to understand the effectiveness and utilization of the feature itself in facilitating order management and tracking.

**Display Coupons from Restaurants:**

4. **Top Redeemed Restaurant (Type 1: App Telemetry):**
   - "Which restaurant is the top restaurant which the students redeem the most coupons?" This question falls under app telemetry as it involves tracking and analyzing user behavior within the app. It focuses on collecting data about coupon redemption activities to identify patterns and trends, which is essential for optimizing the app's performance and marketing strategies.

5. **Coupon Redemption Data (Type 4: Data):**
   - "In average how much coupons redeem each student in relation to the coupons displayed?" This question delves into the data analysis aspect by examining coupon redemption metrics. It seeks to understand the relationship between the number of coupons displayed and the actual redemption rates, providing insights into the effectiveness of coupon offerings.

6. **Coupon Redemption Process (Type 1: App Telemetry):**
   - "How many clicks are needed to redeem a coupon?" This question focuses on app telemetry as it involves tracking user interactions within the app to measure the efficiency and usability of the coupon redemption process. Understanding the number of clicks required provides valuable feedback for optimizing the user journey and enhancing the app's overall usability.



# Analytics pipeline (AP).
Describe and deliver a diagram of your design of your analytics stack/pipeline.

![Pipeline](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/8f7d4cf6-6cbc-4fdf-8c63-c2485c36e68a)


# Architectural design (AD) 
You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid.

In order to show how we are going to work this, we made a model to satisfy all the needs we have and some more that will appear on a near future:
![WhatsApp Image 2024-03-20 at 8 17 28 PM](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/1207f409-d901-41ee-8b00-33252e2431b0)

As we can see we have our logic divided in three groups: Core, Analytics and Notifications. We built this in order to manipulate the different types of notifycations we are going to recieve and send, to make the searches to the firebase and all the data flow between the components we have. 

## Patterns and Styles

In the MVVM (Model-View-ViewModel) architecture, the Model represents the data and business logic, the View is the user interface, and the ViewModel acts as an intermediary between the Model and the View, managing presentation logic and user interaction.

For our project we have:

- Model: Firebase serves as the Model, as it provides the database and authentication for the application. It stores and manages user data such as emails, passwords, and order details.

- View: The different views of the application, such as ordersView and PromotionsView, are the Views. They are responsible for displaying the user interface and responding to user interactions.

- ViewModel: ViewModels, such as OrdersViewModel and LoginViewModel, act as intermediaries between the Model and the View. They manage presentation logic and user interaction. In this case, LoginViewModel handles the login and authentication logic using Firebase Auth, as well as the logic for local storage of credentials. It also provides information about the login status to the View through @Published properties.

<img width="277" alt="Screenshot 2024-03-22 at 10 42 04 PM" src="https://github.com/ISIS3510-202410-Team25/Wiki/assets/78167781/21d03dea-22ae-4d63-af5e-8f61633189de">


We use some patterns for our project:

- Observer Pattern: It is used between the View and the ViewModel through the use of @Published properties. When these properties change, the View is notified and updates its content accordingly.

- Repository Pattern: The FirestoreManager can be considered a repository, as it encapsulates the logic for interacting with the Firestore database. It provides methods for adding documents, querying data, etc., hiding the implementation details of Firebase Firestore from the ViewModel.

- Singleton Pattern: It is implemented in the AnalyticsManager class, where a shared instance (shared) is used to perform Firebase Analytics event logging throughout the application.

![patrones drawio (1)](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/85d54928-3414-48ff-a6d6-c9e607729cb4)



## Depolyment Diagram
It showcases the interaction between the app and Firebase services, including Firestore, Core, Analytics, Analytics Swift, and Auth. Additionally, it depicts the connection between the app and a Cloud Firestore database via the HTTPS protocol.

![arquitecturaSwift drawio](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/2c3fc033-756c-47f0-90f7-d0f51720629d)


# List of implemented features (IF).
List all the features implemented in this sprint.

### User Authentication:

- Implemented user authentication using Firebase Auth.
- Users can sign up and log in.

### Order History:

- Developed a feature to view the history of past orders.
- Retrieved order data from Firebase Firestore and displayed it in a user-friendly format.

### Real-time Updates:

- Implemented real-time updates for order status changes.
- Utilized Firebase Firestore's real-time database capabilities to reflect order status changes instantly in the app (Current order vs Historical Order).

### Analytics Integration:

- Integrated Firebase Analytics to track user interactions and app usage.
- Implemented custom events to monitor user engagement, such as order placements and user sign-ups.

### Biometric Authentication (Face ID) Only for iOS:
- Implemented biometric authentication using Face ID for enhanced security and convenience.

