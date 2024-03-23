# Business questions (BQs).
List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary).
The implemented BQ should be part of the list you made for the Sprint 1 deliverable.

# Analytics pipeline (AP).
Describe and deliver a diagram of your design of your analytics stack/pipeline.

# Architectural design (AD) 
You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid.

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

