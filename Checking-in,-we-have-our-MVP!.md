A minimal viable product (MVP) is a product with just enough features to satisfy early customers, and to provide feedback for future product development. Deciding the MVP for Acebook is the first step towards building the user stories. The idea of the MVP is based on building the smallest possible fully functioning feature.

Planning the MVP allows the group work to stay on track, and for every member to stay connected with the structure of the app. In deciding our MVP we read through the user stories and identified similar groups between them. We decided that there were six significant features we needed our product to satisfy:

1. Users can sign up, login
2. Users can post (posts can have new lines in them, show the date, appear newest post first)
3. Users can comment on posts
4. Users can like posts (the number of likes is visible)
5. Consistent code reviewing: Coverage, style, tests, continuous deployment and integration
6. Staging on heroku/aws

In narrowing down the user stories to model the MVP, we decided that the features 3 - 6 were reliant on the first two; the abilities for users to be able to sign up and login, and for users to post, host the responsibility for the other features to be built upon. We decided that this was the most realistic MVP for Acebook. Our MVP is broken down as follows:

1. Users can sign up
2. Users can sign in 
3. Users can post

To help us plan the MVP we created a diagram of the views:

![](https://github.com/anderscodes/mother_acebook/blob/image_for_MVP/MVP%20MODEL.jpg)

Each view shows the page layout, and the buttons that link (with red arrows) to the paths of the next page. We decided that to fulfil the user stories we would need a **User** class - that deals with the sign up and sign in, and a **post** class that allows users to create posts. From this, we were able to delegate the three main user stories to three pairs in the group:

1. **Users can sign up** - Create React signup path, Create signup form, React inserts data into DB, DB explore
2. **Users can sign in** - Create React signin path, Create signin form, Authenticate sign in
3. **Users can post** - Create React post path, Create React post form

At this point our MVP planning feels solidified, as eager as we are to begin building there is still a lot of research to be carried out. The next steps are to explore, research and implement databases, jest and react paths!

