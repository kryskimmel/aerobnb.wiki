# Reflection Prompts
## 1. Was there something that you really struggled with and had to come up with a creative solution for?

The process of creating a backend clone for _Airbnb_ was an enjoyable experience that allowed me to obtain much insight as to what must be considered when constructing a backend; however, it is not to say that this project did not come without any challenges. One particular moment where I struggled and had to figure out a creative solution for it was when I was creating the logic behind computing the average star rating for each spot (vacation property rental). After testing out various ways to obtain this average, one solution managed to produce the correct output when testing this spec in a development and production environment.



## 2. Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.
Among all of the code that I produced for my API endpoints, I am most proud of the logic within my _Get all spots_ endpoint. Below are snippets of a portion of its code logic:

<img width="829" alt="get-all-spots-with-query-params" src="https://github.com/kryskimmel/airbnb-clone/assets/121524927/c610f284-3d23-43e6-9256-fd978ba87af3">
<img width="829" alt="get-all-spots-average-rating-calculation" src="https://github.com/kryskimmel/airbnb-clone/assets/121524927/509de0ca-db56-4608-80fc-39fd7477b947">

I like how "clean" and organized the code looks, as shown in the top screenshot of how the query parameter logic is set up. As for the bottom screenshot, I was happy with the simplicity and fewer lines of code used to calculate the average ratings for a spot.

Throughout my project, there is code that can definitely be improved. For instance, the code logic I have in my _Edit a booking_ endpoint works, yet it can be refined by utilizing alternative simpler syntax or combining certain statements while omitting unnecessary lines of code. 



## 3. Is there any section of code that you think is particularly clean/maintainable?
Aside from the code snippets shared above, another section of code that seems to be particularly maintainable comes from my _Create a review for a spot based on the spot's id_ endpoint:

<img width="829" alt="create-a-review-based-on-spots-id" src="https://github.com/kryskimmel/airbnb-clone/assets/121524927/337dbcf4-d903-49dc-898f-bae221dd82f0">



## 4. Was there anything you did to make the code DRYer?

Although my code can be DRYer, I was able to eliminate some redundancy such as when certain endpoints required authentication, authorization, body validation checks, and an error to send if a resource did not exist in the database. Rather than repetitively typing out the code for these functions, I created middleware for each of these and stored them in a folder separate from where my API router files are. To use the middleware, I would just load them into the router module.



## 5. What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?

The biggest struggle I faced during the project was organization. I learned that if I am not organized from the beginning, then continuing with the project will become gradually confusing as more files and code logic are created. I believe it is imperative to have an idea of what the overall output should be, but also planning out each feature and its related endpoints must be done as well. This would involve setting up the database schema before working on features, creating necessary associations among models, finding patterns across endpoints, and creating middleware that would execute common functions in an attempt to promote "DRYness". This would be a lesson that I would undoubtedly carry with me to my next project.



## 6. What did you learn about yourself as a solo programmer?

This project has made me realize that I have a strong preference for clean, modular code and that I am detail-oriented.



## 7. Were there any tools that you used to improve your workflow?

The tools that I used to improve my workflow include GitHub's Projects feature (for Kanban board), Airbnb clone API documentation, and markdown files (for note-taking). 



## 8. Is there something you would have done differently if you were to do it over again?

If I could do things differently if given the chance to do this project all over again, I would definitely have everything planned out with all code for models, migration, and seeder files set up before working on each feature's endpoints. I would also try time management techniques such as time blocking so that an adequate duration of time is spent focusing on the project.



## 9. Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?

One thing that I would have liked to have done but did not have the time to do was to look into each endpoint and make sure that every possible case was accounted for so that there would be a low-to-no chance of a user running into unexpected errors. To have been able to do this, I would have needed better organization and time management to ensure that everything would be done on time. I would also need to stay on a task until I see that it is fully completed (checking that all cases are covered) before moving on to the next task or feature.


## 10. Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?

When it came to testing my work in a production environment, it was then that I felt a mild sense of wanting to give up as some of the code that I spent much time typing out for certain endpoints did not produce the correct outputs as it did when testing my code locally. Although it was slightly discouraging to see, I persevered as I knew that there was something that can be done toward it, and with a little more time, I managed to fix the issues. Knowing that I was so close to completing the project was also why I could not see a reason to give up.



## 11. Is there something that you're excited about working on more in the future?

In future projects, I am most excited about coming up with coding solutions that are clean, maintainable, and that follow the DRY principle.



## 12. What did you learn about backend development?

I learned that there are numerous components involved in the backend of a web application, each serving a prominent role, whether that be in connecting to the server, setting up the database, ensuring the protection of users against CSRF attacks, etc. The backend of a project is a critical component for any dynamic website.



## 13. What parts of backend development are a good fit with your interests and goals? What parts are not?

Knowing how to create and organize a database, as well as retrieving requested information from the database are a good fit with my interests and goals as I am currently interested in applications that involve inventory management. 



## 14. If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?

Receiving help from my instructor and utilizing the resources provided by App Academy were very much helpful in completing this project, especially in getting it started. However, if given more time to research official documentation about the framework being used and other unfamiliar components, I believe I could complete a similar project independently without an instructor.



## 15. What other features can you add to your project?

Another feature that would be a nice addition to my project would be to add more query filters for certain parameters of the _Get all spots_ endpoint, such as a filter for returning results that include certain words within the description of a spot, or returning results of spots filtered by city, state, and/or country.



## 16. Is there any advice you could give to another developer looking to do the same thing as you?

The biggest piece of advice that I can give to another developer looking to create a backend for a project is to stay highly organized by having a plan, creating the frame/skeleton of the plan before working on any features or tasks, and sticking to the plan as much as possible. Always take notes especially if you need to remember to go back to something later on, and use your time wisely.
