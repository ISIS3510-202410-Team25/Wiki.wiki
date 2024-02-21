# Functional Scenarios

# Quality Scenarios

Luis Felipe Dussán 

<img width="1593" alt="Captura de Pantalla 2024-02-20 a la(s) 11 00 27 a m" src="https://github.com/ISIS3510-202410-Team24/Wiki/assets/78167781/95de9080-62c3-4c84-80f5-4a83fdfd2d4b">

<img width="1593" alt="Captura de Pantalla 2024-02-20 a la(s) 11 01 13 a m" src="https://github.com/ISIS3510-202410-Team24/Wiki/assets/78167781/76ee6d89-87c3-4327-89a1-337772ac4786">

(Template)
| Element | Description|
| --------- | ------------------------- |
|Scenario name||
|Quality attributes||
|App status and context||
|Changes in the context ||
|System reaction||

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