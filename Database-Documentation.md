# Database Documentation

## Design
During the design process, it was important to take into consideration all of the details that would be shown on each page of the application. By considering all of that, we were able to create a design that requires fewer queries to retrieve all the relevant details for each page.

We chose Firebase Firestore as our NoSQL database solution due to its ease of use, powerful querying capabilities, and real-time data synchronization features. Firestore is a document-based database, which allows for flexible data structures that can evolve over time.

## Data Modeling
Firestore organizes data into collections of documents. We decided on collections for Posts, Users, and Likes. Each document in a collection has a unique ID and contains key-value pairs (fields) that store the data.



### Entities in the database include:
### Posts:
* An ID for the post
* An author of the post
* A description or content
* The likes on the post
* A location tag for the post
* The time that the post was published

![Screenshot 2023-04-28 233654](https://user-images.githubusercontent.com/106686456/235258935-fda32a27-7334-4627-b969-20f6f5676bda.png)

### Users:
* An ID for the user
* An email for the user
* A boolean to identify whether the user’s account will be private or not
* A bio for the user
* A user’s publicly shown name
* Time remaining for the user

![Screenshot 2023-04-28 233748](https://user-images.githubusercontent.com/106686456/235258962-9e1f1fe1-b23a-4173-a3fa-6204b1d7adb6.png)

### Likes:
* The ID of the post that was liked
* The ID of the user that liked the post
* A value for the like

![Screenshot 2023-04-28 233724](https://user-images.githubusercontent.com/106686456/235258984-6dfe095f-3b95-4ed2-be60-e96305d248c5.png)


## Consistency Model
We implemented an eventual consistency model in our database, which allows for higher performance and availability at the cost of temporary data inconsistencies. This model is well-suited for our application, as most of the data we store is not highly sensitive, and small inconsistencies can be tolerated.

## CRUD Operations
All interactions with the database are done using regular Firestore queries to perform Create, Read, Update, and Delete (CRUD) operations.

## Scalability and Performance
Firestore is designed to scale automatically with the growth of the application. It provides horizontal scaling, enabling the application to handle a large amount of data and users without compromising performance. Firestore also takes care of sharding and indexing, making it easy for developers to focus on application development.

## Security
Firebase provides built-in security features, such as authentication and authorization mechanisms, to ensure that only authorized users can access and modify data. We use Firebase Authentication to manage user authentication and Firestore Security Rules to define access control for our database.

## Monitoring and Maintenance
Firebase offers performance monitoring and real-time insights into database usage, helping us understand how the application is interacting with the database. We utilize Firebase Console to monitor the health and performance of our Firestore database.

## Backup and Recovery
Firestore automatically handles data replication and provides managed export and import operations, allowing us to create backups of our data. We can configure the frequency of backups and the retention policy as per our requirements. In case of data loss or failure, we can restore the data from the backup.

## API and Integration
We interact with Firestore through the Firebase SDK, which provides a simple API for CRUD operations and real-time updates. This enables seamless integration with our application and other Firebase services, such as Firebase Authentication, Firebase Storage, and Firebase Cloud Functions.