# Design moments

## Week 1

- In the first week we considered which database to use for storing user information. We were deciding between MySQL and
  H2, but ultimately agreed on H2 because of its simplicity, deployability, and developer friendliness. Although MySQL
  has better scalability and is probably a better choice for bigger, real world applications. For this lightweight of a
  project H2’s in-memory operations meant quicker and easier development and testing. We were also more familiar with it
  from our time in class.
- We decided to build the frontend with React and Typescript because some of us have used it before.
- We decided to use Spring Boot for the backend because all of us are familiar with it, and it allows us to implement all
  our requirements.
- We came up with the functional and non-requirements for our project. This allowed us to create the first tasks and
  made sure that we were all working towards the same goal.
- We create a mock-up of the application's visual. It is available at this address: https://www.canva.com/design/DAGV0BcZ0Tw/xiBuovX24McS7dju8vM5Ng/edit?utm_content=DAGV0BcZ0Tw&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

## Week 2

- We reached a point where the frontend and backend teams had been working independently, but were now blocked on the
  communication between the two. We agreed on the endpoints and DTOs used for communication between frontend and
  backend, as well as the general flow of requests and responses between the two. This required a lot of thinking about
  what information we needed and when we needed it, as initially we were sending lots of information up front causing a
  considerable slowdown.
- We realised that we wouldn't be able to implement all the functionalities of our app that we had originally planned in
  the available time. This is why we decided to only implement one game and the pokémon search.

## Week 3

- We decided to rename some of our classes and endpoints. This simplified the API calls and made
  them more straightforward.
