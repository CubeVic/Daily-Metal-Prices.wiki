Welcome to the Daily-Metal-Prices Plans.

This repository holds the scripts aiming to do the following
1. Fetch data about the price of 4 metals Gold, Silver, Platinum, and Palladium.
2. Save the price in a database 
3. For the database I use [SQLModel](https://sqlmodel.tiangolo.com/) (an ORM for python)
4. I want this repository to be a microservice in the future from where I can pull the prices of the metals. 


# Description
1. **Risk:** Things I think are real and that I want to change at some point 
2. **Current:** The status of the repository in a brief summary
3. **Next:** The next steps I want to take
4. **Thought:** Just things in my head, ideas that might work, or directions I want to take.

***

# :rotating_light: Risk
[ ] Pulling the data from [GoldAPI.io](https://www.goldapi.io/dashboard?tab=0) this is a paid service with a free tier (500 requests per month) it was the best API that I found, but I want to change it or make my own.  

***

# :newspaper: Current
[X] Fetch data from the GoldAPI (Metals prices, API usage).  
[X] Database holds the data (using [SQLModel](https://sqlmodel.tiangolo.com/)).  
[X] API to feed the database with the data fetched from GoldAPI.  

***

# :dart: Next
[ ] Create an API that allows another system to fetch the data from the Database.  
[ ] Logic to avoid fetching data from the GoldAPI if there are records in the database less than 4hr old.  
[ ] Find alternative data sources for the prices.  

***

# :point_up: Thought
1. Not happy with the implementation of the API to the database. -> I want to refactor.
2. Use [FastAPI](https://fastapi.tiangolo.com/) (since it is from the same developer from [SQLModel](https://sqlmodel.tiangolo.com/)) to create the API to be consumed by another system.