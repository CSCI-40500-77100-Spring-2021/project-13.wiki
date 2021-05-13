So, in our product (myDay) we have a Journal section where users can post pretty much anything (since it's a journal after all). To post and retrieve the posts we implemented a mini microservice which has few other small microservices as its dependency. 

## Diagram
![Microservice Diagram](https://github.com/CSCI-40500-77100-Spring-2021/project-13/blob/master/images/microservice-diagram.png)

### Explanation
In the diagram, there's a lot of stuff going on. So, let's break it down. If we look in the middle section, we see two different (micro) services. Posts Service is in the charge of making new posts, editing an existing post or deleting it. Query Service on the other hand, only used for retrieving the posts. OK, but how do they work? And what's the point? Let's go through an example:

1. When a user makes a new post or edit or delete an existing post, myDay React App calls the Posts Service to take the post and save it in its own database, and send the same data to the Query Service with an event.
2. Then the Posts Service reports to the Event-Bus that, "Hey, someone made a new post!". 
3. Event-Bus then distribute the Posts Service's message to all the (micro) services, including the Posts Service itself. 
4. Query Service receives the message, and save the same data sent by the Posts Service, in its own database. 
5. myDay React App then calls the Query service to retrieve all the posts. 

So, what's the point of having one service for POST and one service for GET requests? Well, since this is such a small app it looks over complicated. But, imagine if we have a Comments Service, where users can make comments on the posts. Then to get the posts, we need to call the Posts Service and to get the comments we need to call the Comments Service, so two different calls just to get the data back to the user, which is not that efficient. So, the Query Service takes both the posts and comments associated with each post, and save it all under one database. And with one single call from the myDay React App, it sends all the posts and comments associated with each post back to the user.

Each microservices are lightweight, self-contained and has their own database. 

Both Posts and Query Services are called asynchronously from myDay React App.

***
### How to communicate with the Query Service?
All the services are hosted on Vercel and the Query Service REST API link is: https://myday-query.vercel.app/posts. 
To communicate using curl, type the following command on your terminal: `curl -v https://myday-query.vercel.app/posts`
