# Functional Scenarios

# Quality Scenarios



(Template)
| Element | Description|
| --------- | ------------------------- |
|Scenario name||
|Quality attributes||
|App status and context||
|Changes in the context ||
|System reaction||

Luis Felipe Dussán 

| Element | Description|
| --------- | ------------------------- |
|Scenario name |Slow Network Response|
|Quality attributes| Responsiveness, Usability|
|App status and context | The app is in its usual state, running smooothly, providing a visually appealing and responsive user interface.|
|Changes in the context| The phone notify the user that it has a slow netowork, the user attempts to interact with the app by browsing through restaurant options.|
|System reaction | The app detects the slow network response and adjusts its behavior. The app provides feedback on the loading progress and may implement asynchronous loading of restaurant data, enhancing usability despite network challenges.|

| Element | Description|
| --------- | ------------------------- |
|Scenario| Event Traffic Surge|
|Quality attributes| Scalability, Resilience|
|App status and context| The app is running smoothly during regular usage. It´s 11 am no one is having lunch at that time|
|Changes in the context| It´s 12 pm. The number of concurrent users sharply increases, and the server load rises significantly since its peak time|
|System reaction | The app's server detects the increased load and dynamically scales resources. Load balancing ensures that all users experience responsive performance.|

Leonidas

| Element | Description|
| --------- | ------------------------- |
|Scenario name |Low Luminosity Environment for App Usage|
|Quality attributes| Accessibility, Usability|
|App status and context | The user launches the app in a low luminosity environment, such as a dimly lit room or outdoor area at night|
|Changes in the context| The user experiences difficulty in reading text, identifying buttons, or navigating the app due to low luminosity conditions|
|System reaction | The app detects the low luminosity environment and adjusts its display settings to enhance visibility and readability for users with varying levels of visual acuity. It offers a high-contrast display mode or a dark theme option to reduce eye strain and improve readability in low light conditions|

| Element | Description|
| --------- | ------------------------- |
|Scenario| Sudden Loss of Internet Connectivity|
|Quality attributes| Eventual Connectivity, Resilience, Usability|
|App status and context| The user is in the middle of placing an order using the delivery app near the university campus.|
|Changes in the context| The user's device unexpectedly loses internet connectivity due to network fluctuations or signal interference|
|System reaction | The app detects the loss of internet connectivity and displays a friendly and informative message informing the user about the issue. It employs offline caching techniques to store critical data locally and allows the user to continue browsing restaurants or reviewing previous orders offline|

Santiago 
| Element | Description|
| --------- | ------------------------- |
|Scenario| Low Memory Conditions|
|Quality attributes| Performance, Resilience|
|App status and context| The user is actively using the app on their smartphone.|
|Changes in the context| The phone starts running out of memory due to other background processes or apps.|
|System reaction | The application should intelligently manage memory usage, potentially by releasing resources or optimizing image loading. If memory gets critically low, the app might prompt the user to close other applications or free up space.|

| Element | Description|
| --------- | ------------------------- |
|Scenario| High Server Load|
|Quality attributes| Performance, Scalability|
|App status and context| The user is actively using the app during peak hours.|
|Changes in the context| There's a lot of data being pushed to the server, potentially due to high traffic.|
|System reaction | The application should handle the increased server load, focusing on minimal impact on user experience. This may involve load balancing, optimized database queries, and efficient caching strategies.|

Juan Esteban
| Element | Description|
| --------- | ------------------------- |
|Scenario name| Foreign Student's Language Barrier|
|Quality attributes| Accessibility, Internationalization, Usability|
|App status and context| The app is currently displaying nearby gastronomic options around the university campus. |
|Changes in the context | A foreign student, who does not speak Spanish, tries to utilize the application to explore gastronomic options around the university campus.|
|System reaction|The application presents a language selection menu upon startup or during the initial setup process. This menu allows the foreign student to choose their preferred language from a list of supported options|

| Element | Description|
| --------- | ------------------------- |
|Scenario name| User Authentication Failure |
|Quality attributes|Security, Usability|
|App status and context| The user attempts to log in to the app using their credentials to access |
|Changes in the context | The user encounters authentication failure due to various reasons such as entering incorrect credentials|
|System reaction|The app offers convenient account recovery options such as password reset|