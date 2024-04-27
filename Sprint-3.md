# Eventual Connectivity Strategies

### Implemented Eventual Connectivity Strategy:

1. **Initial Connectivity Check:**
   - When the `promotionsView` appears (`onAppear`), the application checks for internet connectivity using the `isConnectedToNetwork()` function from the `Reachability` class.
   - If there is connectivity, the application proceeds to load the coupons from Firestore.
   - If there is no connectivity, an alert is shown to the user indicating the lack of connection.

2. **Handling Connectivity during Data Loading:**
   - Loading coupons from Firestore is only done if connectivity is available.
   - If the connection is lost during data loading, there is no specific handling in this code to attempt automatic reconnection.

### Managed Eventual Connectivity Scenarios:

1. **Initial Connectivity:**
   - The application checks connectivity at the start to determine if it can load coupons from Firestore.

2. **Connectivity During Data Loading:**
   - The application ensures there is connectivity available before attempting to load coupons. If the connection is lost during this operation, data loading stops, and there are no attempts at automatic reconnection.

### Caching Strategy:
**Caching Images with Kingfisher:**

- The application utilizes the Kingfisher library to cache images of orders stored in the database.
- Images are fetched from the database and cached upon request.
- A placeholder is displayed while the system checks for internet connectivity. If there is no internet connection, the application retrieves the images from the cache. If there is connectivity, it fetches the images from the database.

### Possible Improvements:

1. **Automatic Reconnection Handling:**
   - We could implement logic to attempt automatic reconnection if the connection is lost during data loading. This could enhance the user experience by allowing the application to continue trying to load data when the connection is restored.

2. **Connection Status Indicators:**
   - Adding visual indicators to inform the user about the connection status, such as an icon that changes color to indicate connectivity status.

3. **Data Caching Mechanism:**
   - We implemented a caching mechanism for previously loaded coupons. This would allow the application to display locally cached data when there is no connectivity, providing a smoother user experience.

## Multithreading Strategy
**Firestore Read and Write Operations:**

- Background threads are used to perform read and write operations in Firestore. This is done to avoid blocking the user interface while waiting for the database response.
- In the fetchData method, the Firestore query is executed on a background thread using DispatchQueue.global(qos: .background).async.
- In the deleteOrder method, deleting a document from Firestore is also done on a background thread.

**User Interface Update:**

- After background operations are completed, DispatchQueue.main.async is used to update the user interface with the obtained results.
- For example, after retrieving documents from Firestore in fetchData, self.documents is updated on the main thread so that the user interface reflects the changes.

**Preventing UI Blocking:**

- During data loading, a progress indicator (ProgressView) is shown to indicate to the user that data is being loaded.
- This allows the user interface to remain responsive even while network operations are being performed.




a. List all the features that you will deliver in this sprint (including those that you already had in Sprint 2).

- Show coupons of the restaurants
- Display a map showing restaurants near the user 
- Display in the map which restaurants have better score
- Display of Current Orders.
- Display of Historical Orders.

b. Specify what are your BQs for this sprint.
- Amount of clicks until order creation
- Amount of current and historical orders

c. Specify what is your eventual connectivity strategy(ies).

In the case the user lacks internet connection, the last restaurants consulted will be shown as they will be stored locally. Alongside this, a message will be displayed announcing to the user about the status of the application.

d. Specify what is your local storage strategy(ies).

Restaurant and product images will be stored locally to reduce the overall overhead of consulting them from Firestore every single time.

e. Specify what is your multi-threading strategy(ies).

As for the multithreading strategy, every single call to Firebase's Firestore is done on separate threads, thus allowing the application to fetch data asynchronously. This is done via Kotlin's suspend/await API and delegating the coroutines to separate threads.

f. Specify what is your caching strategy(ies).

Last consulted restaurants will be cached, allowing the user to fetch the restaurant information much quicker and, in the case of a disconnection from the internet, allow for eventual connectivity.


## Ethic Video
Link: [Video](https://www.canva.com/design/DAF9dbM6Q_c/W_lpfXBXpENvaJuUsPNh-g/edit)