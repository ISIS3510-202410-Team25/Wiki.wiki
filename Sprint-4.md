# Value proposition
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69703123/ac041177-21a8-4610-8f8e-62f06f5f3e42)

## Justified Value Proposition:

### Implemented Features:

- Restaurant Map: Users can visualize the location of restaurants on a map, providing them with an overview of the available options around the university campus.
- Visual Restaurant Rating: Through a smart feature, restaurants are highlighted on the map with different colors based on their rating, allowing users to quickly identify top-rated options.
- Share Reviews: Users have the ability to share their experiences and reviews of restaurants with friends through the app, fostering engagement and community within the platform.

### Addressed Business Questions:

- Customer Needs: The app addresses the need to discover new dining locations by providing users with a visual view of nearby restaurants on a map, along with the ability to quickly identify top-rated options.
- Competitive Advantage: The visual restaurant rating feature on the map provides a competitive edge by enabling users to make informed decisions about where to eat based on other users' ratings, potentially influencing the overall user experience.
- Market Demand: Continued monitoring of user interactions and market trends suggests a high demand among university students and staff for a convenient and efficient dining experience, especially when quick access to information about the quality of nearby restaurants is available.

### Collected Data:

- User Engagement: Ongoing analysis of user interactions with the app informs future updates and user engagement strategies, ensuring the app continues to meet user needs and preferences effectively.
- Market Trends: Continuous monitoring of dining preferences and ordering trends allows for timely adjustments to offerings and promotions, ensuring they align with user demand.

### Pending Enhancements:

- User Interface Optimization: Continued optimization of the user interface ensures a seamless and intuitive experience, including improvements to navigation and information presentation on the restaurant map.
- Implementation of Review Sharing Feature: While the review sharing feature is already implemented, additional enhancements can be made to further encourage user participation and community-building within the app.

# Swift
# Micro-optimization


### Current Performance

INSTRUMENTS

For application analysis, we ran Xcode's profiling tool called Instruments, through which we could analyze various metrics in detail. Specifically, we focused on RAM usage and graphical performance. By leveraging Instruments, we gained insights into how the application utilized memory and how efficiently it rendered graphics, allowing us to identify areas for optimization and enhance overall performance.

<img width="870" alt="Screenshot 2024-05-26 at 9 51 25 PM" src="https://github.com/ISIS3510-202410-Team25/Wiki/assets/78167781/ae2581d5-872e-482a-b473-e6db09a00444">

We could analyze there are no leaks. 


<img width="906" alt="Screenshot 2024-05-26 at 9 51 55 PM" src="https://github.com/ISIS3510-202410-Team25/Wiki/assets/78167781/075880a8-236e-48df-9c6b-e3fde201acdc">

In the gpu rendering we could observer sobre red areas that indicates the are  views which are redenreded several times

- Improvements

We can simplify state management and prevent unnecessary recreation of the view by moving states that don't change frequently out of the main view. Additionally, let's use @ObservedObject instead of @StateObject for the viewModel if it's injected from a parent view and doesn't need to be recreated when the view changes.

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/b9dac73f-c37a-4eb7-88ce-4fc40c96841b)

New Version

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/e36676eb-24e8-462a-be66-bdb00e17038c)



In the body of the view, we're handling data loading and updating the counters for active and inactive orders. However, these tasks can be resource-intensive and might block the main thread, affecting the UI responsiveness.

Currently, we're updating the counters directly on the main thread after loading the data. Instead of doing it this way, we can use DispatchQueue to move the counter updating logic off the main thread, reducing the workload in the view body and keeping the UI responsive.

Here's the part of the current code where we're updating the counters:

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/6b327d43-605a-42ab-b3b8-f280de2574db)

And here's how we can improve it using DispatchQueue:

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/0405b1cf-abff-4115-accb-eddd9788f435)

Another micro-optimization that could be done in the code is to avoid unnecessary repetition of document filtering to count active and inactive orders. Currently, we're filtering viewModel.documents twice within the DispatchQueue closure blocks. Instead, we could perform the filtering once and then use the results to update both counters. This would reduce code duplication and improve program efficiency.

Here's the current code where filtering is repeated:

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/ddb85534-d7cb-4fe5-9788-f2f8d47923cc)

And here's how we can optimize it by removing the filtering duplication:

![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/61173188/262f9670-c541-403f-a040-24f8f80c38a3)

## New Features and BQs

### Business Questions:

- How can we improve the user interface to enhance user engagement and facilitate easy access to key sections of the app, such as restaurant discovery, ordering, and account management?

Feature: Home Screen Redesign

- How can we streamline the ordering process to allow users to place orders quickly and efficiently without the need to navigate through multiple screens, thereby improving user convenience and satisfaction?

Feature: Order Placement from Home

- How can we empower users with greater control over their orders and minimize errors during the ordering process by introducing a feature that allows them to review and manage their orders before finalizing them?

Feature: Shopping Cart View


# Android
# Micro-optimization

Our application underwent multiple restructuring phases to incorporate best practices aimed at enhancing performance across all functionalities. We segmented our development process into four distinct repositories, allowing for a transparent view of our progress over time. The most significant improvements were made in the realm of navigation, entity and screen structure, and Firebase connectivity and communication.

Before:
https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/7d941b00-3fa1-40cc-95fa-11e714a178ff

After:
https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/40bbef60-087c-41b5-881f-236016c857ed


Initially, our app navigation strategy involved stacking screens on top of each other, which led to memory leaks and consequent app crashes. To address this issue, we transitioned to a more efficient stack-based navigation model. Now, each new screen navigated to is placed atop the home screen, and when the user returns, the previous screen is popped from the stack. This new approach significantly improved app stability and performance.

Before:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/ae7a455e-4ba3-4a38-b163-2b7383763f7b)

After:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/ce6472a5-6097-405e-bfc5-6b8631c123f0)

In terms of entity management, we overhauled our previous structure to implement a use-case-based approach for each entity, facilitating more streamlined and efficient data handling throughout the app.

Before:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/766851ec-5117-4f46-99f3-6754cd6bf5a9)

After:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/0c8e1880-6689-443b-b582-3157e71bd668)

Furthermore, we introduced a dedicated repository to manage data received from Firebase. By optimizing data retrieval and manipulation operations within our CRUD operations, we significantly enhanced query performance, resulting in a faster and more responsive user experience.

Before:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/ae8e7b8d-cc97-4568-9e9a-a349ca0eb5f2)

After:
![image](https://github.com/ISIS3510-202410-Team25/Wiki/assets/69644320/c1e77142-81ef-464f-a674-0249f6229810)



# Video Etica
video: https://youtu.be/Keoadqe0N8Q