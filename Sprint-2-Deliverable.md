# Business questions (BQs).
List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary).
The implemented BQ should be part of the list you made for the Sprint 1 deliverable.

We implemented an analytics in which we can see how many times the user logs in, and when they enter the application this helps us solve the following Business Questions.

As well as three features, the orders view feature, login and authentication , and promotions feature. 

1. **Authentication success rate: Type 2**: How many users trying to authenticate are successful? Type 2. This provides information about the user experience during the login process.

3. **App Usage Patterns: Type 1**: How often do users log into the app and when do they log in? This can help identify busiest times and peak usage times.

4. **Identification of technical problems: Type 1**: Are there recurring errors during the registration or login process? Identifying and resolving these technical issues can improve user retention and customer satisfaction.


**Orders View:**


4. **Orders Rate (Type 3: Features and Type 1: App telemetry ):**
   - "What is the rate of orders added in relation to orders bought?" This question directly pertains to the functionality and performance of the Orders View feature. It aims to understand the effectiveness and utilization of the feature itself , and is type 1 since it gives us a value , in relation of the telemetry of the feature.

**Promotions View:**

5. **Top Redeemed Restaurant (Type 1: App Telemetry and Type 4. ):**
   - "Which restaurant is the top restaurant which the students redeem the most coupons?" This question falls under app telemetry as it involves tracking and analyzing user behavior within the app. It focuses on collecting data about coupon redemption activities to identify patterns and trends, which is essential for optimizing the app's performance and marketing strategies. Also is type 4 since this is data that we can sell to companies , regarding their coupons strategy. 


6. **Coupon Redemption Data (Type 4: Data):**
   - "In average how much coupons redeem each student in relation to the coupons displayed?" This question delves into the data analysis aspect by examining coupon redemption metrics. It seeks to understand the relationship between the number of coupons displayed and the actual redemption rates, providing insights into the effectiveness of coupon offerings.

7. **Coupon Redemption Process (Type 1: App Telemetry):**
   - "How many clicks are needed to redeem a coupon?" This question focuses on app telemetry as it involves tracking user interactions within the app to measure the efficiency and usability of the coupon redemption process. Understanding the number of clicks required provides valuable feedback for optimizing the user journey and enhancing the app's overall usability.



# Analytics pipeline (AP).
Describe and deliver a diagram of your design of your analytics stack/pipeline.

![Pipeline](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/8f7d4cf6-6cbc-4fdf-8c63-c2485c36e68a)

- Data layer: Our applications are based on an architecture where all your raw data reside in this layer, it is important to make clear that the data is unstructured. This setup allows us to efficiently manage and process information, providing a solid foundation for our solutions. The data comes from the users and the restaurants.
- Ingestion & Integration layer: Here's the paragraph: Reading the data from data sources into data processing involves giving the data the format used by the pipeline using REST endpoints and the Firebase REST API.
- Storage layer:Saves data in a format that is understandable by the system. In this case we are using a no sql database that uses JSON documents that is called firebase.
- CAP: This is basically the consistency, availability and partition tolerance that the app should implement.
- Processing layer: this layer implements functionalities such as: Aggregation, mix data sources, pre-calculate data... This could use on real time or batch processing. So this will help us to build the features of our app and update them.
- Presentation layer: Here we present insights through notifications or email when the user sing in with google for example, or when there is a new offer.


# Architectural design (AD) 
For the architectural design we have implemented as for the style, a client-server style using native mobile applications for the client and Google's Firebase as out main server as shown below.

![serverclient](https://github.com/ISIS3510-202410-Team25/Wiki/assets/16673868/3531a376-b7d7-4506-babd-6ba79de06ea5)

More specifically, Firebase allows us to use a serverless model in an almost seamless way with high availability, auto scaling and high cohesion and low coupling. This is achieved by using each server component as a facade where Google allows us to consume on-demand their resources without worrying about specific implementation. Behind the curtains, these facades are calling the modules via REST HTTP requests.

The following diagram is the database diagram model. It was built considering every business question from the previous sprint, as well as the ease of implementation, clarity and entity decoupling. The database is hosted in Firebase's Firestore, which is a document oriented JSON database. As per the access to the data, we implemented a singleton pattern, ensuring that entities are created on a point of the application leaving making available to perform sanity checks and assertions over the data to ensure quality.

![class-diagram](https://github.com/ISIS3510-202410-Team25/Wiki/assets/16673868/06107c09-8d81-456e-8e11-7c4ad64260f0)

As we can see we have our data logic divided in three groups: Core, Analytics and Notifications. Core composes all the entities that are used to serve the minimum utilities for the app to function. Notifications composes all the types of notifications being sent to and from the users and restaurants, they are separate as in the future, the notifications should be handled in a separate module dedicated to messaging and notifications. Lastly, Analytics entities are data used solely for reporting and analytic purposes. We also heavily leverage the capabilities of Firebase's analytic utilities to further analyse every aspect of our app.

Aside from that, this flexible model allows for fast querying when properly configured as indexing the data by the most important fields yields fast results. Also its flexibility allows for hot-swaps in the model without compromising the integrity of the model. If more information is required, the model can be extended by adding onto it rather than replacing the core of the model itself. If more analytics are required, entities can be added and still use the lightweight core as leverage.


## Patterns and Techniques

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

## Deployment Diagram
It showcases the interaction between the app and Firebase services, including Firestore, Core, Analytics, Analytics Swift, and Auth. Additionally, it depicts the connection between the app and a Cloud Firestore database via the HTTPS protocol.

![arquitecturaSwift drawio](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/2c3fc033-756c-47f0-90f7-d0f51720629d)

# List of implemented features (IF).
List all the features implemented in this sprint.

### User Authentication:

- Implemented secure login via Firebase Auth, allowing complete trust between the user and the Firebase's servers.
- Users can sign up and log in with basic account creation.

### Order History:

- Developed a feature to view the history of past orders.
- Retrieved order data from Firebase Firestore and displayed it in a user-friendly format.

### Promotions Displayed :

- Implemented real-time updates for new restaurants promotion changes.
- Utilized Firebase Firestore's real-time database capabilities to reflect status changes instantly in the app regarding Promotions offers. 

### Real-time Updates:

- Implemented real-time updates for order status changes.
- Utilized Firebase Firestore's real-time database capabilities to reflect order status changes instantly in the app (Current order vs Historical Order).

### Analytics Integration:

- Integrated Firebase Analytics to track user interactions and app usage.
- Implemented custom events to monitor user engagement, such as order placements and user sign-ups.
- Implemented crash analytics to track application failure points.

### Biometric Authentication (Face ID) Only for iOS:
- Implemented biometric authentication using Face ID for enhanced security and convenience.

### Biometric Authentication (Fingerprint) Only for Android
- Implemented biometric authentication using Fingerprint for enhanced security and convenience.

### Ethic Video
[Ethic Video #2](https://www.youtube.com/watch?v=2AJduNkcPsg&feature=youtu.be)