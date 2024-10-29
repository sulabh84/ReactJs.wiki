### Overview
* ![image](https://github.com/user-attachments/assets/4bbf3b14-299d-421f-893a-c51b477fa40f)
### How Authentication works
* ![image](https://github.com/user-attachments/assets/c10dff21-2f29-40c4-a8ac-f2c46119726c)
* ![image](https://github.com/user-attachments/assets/151a93e9-4a1a-4094-847e-582bda27664e)
* ![image](https://github.com/user-attachments/assets/ae91c9d1-4d09-4f7d-8305-68557f692edd)
* ![image](https://github.com/user-attachments/assets/f07de91e-4b77-43a9-a9c6-77bdc5ac329d)
* ![image](https://github.com/user-attachments/assets/ac284970-6fdf-48d7-987a-d447002681e8)
* ![image](https://github.com/user-attachments/assets/3aa0e164-78d0-418a-be4b-8f9308ccd475)
### Project Setup & Route Setup
* ![image](https://github.com/user-attachments/assets/7b0236b7-2149-42e9-92a0-e6f3673dbd20)
### Working with Query parameters
* ![image](https://github.com/user-attachments/assets/aaf505ca-cea0-4fb2-92b4-a7e79f450779)
* ![image](https://github.com/user-attachments/assets/271b297f-c48b-46a2-9029-0a9bb709a991)
* ![image](https://github.com/user-attachments/assets/8d578006-e7d8-4e52-b187-c4d3aeb6ce3d)
* ![image](https://github.com/user-attachments/assets/fdf6bfa0-18ef-452e-84b5-a5f4ab997eff)
* ![image](https://github.com/user-attachments/assets/d5146ae2-8c5a-4d15-a157-0c41bacd824e)
* ![image](https://github.com/user-attachments/assets/afdc6dd3-84bd-4fbd-bb61-714fb2cd7a1e)
### Implementing the Auth Action
* ![image](https://github.com/user-attachments/assets/fdc97020-cb80-4d33-9851-b11be7baebac)
* ![image](https://github.com/user-attachments/assets/90c09a2c-99f3-479c-8a12-e69336802a1b)
* ![image](https://github.com/user-attachments/assets/31f4e870-e2c9-4e35-8ea9-e2fb2784b749)
* ![image](https://github.com/user-attachments/assets/5bd482f6-5d0b-41d5-a134-5e99c9626bbc)
* ![image](https://github.com/user-attachments/assets/7cbc78d7-f3b8-44dc-a285-6fa4d09e03d3)
* ![image](https://github.com/user-attachments/assets/a9b299f8-3c0a-4411-835d-7205ce33fa26)
### Validating User Input & Outputting validation Errors
* ![image](https://github.com/user-attachments/assets/470bceea-b3a9-4bd2-9a30-8d186f4498e6)
* ![image](https://github.com/user-attachments/assets/76957626-ce74-4b67-b600-550d7a246c49)
* Now some indication that we are submitting the use data
* ![image](https://github.com/user-attachments/assets/8a81485d-8eca-4629-a987-d45c2f9cd20c)
* ![image](https://github.com/user-attachments/assets/69ba540d-c178-4ad2-b27b-549226cb9013)
* ![image](https://github.com/user-attachments/assets/c18539ba-5b16-4a70-a5a3-a5a8a2c12813)
### Attaching Auth tokens to Outgoing Requests
* we can store the token after authentication. There are various options to store the token like cookie, browser local storage 
* ![image](https://github.com/user-attachments/assets/b7524fc0-b1a1-475b-808f-66bd213c3e84)
* ![image](https://github.com/user-attachments/assets/58b2591f-edf5-4bb0-b2e3-6117bb20304c)
* ![image](https://github.com/user-attachments/assets/f6c34ddd-57ea-4919-a21a-c636dbb3e50e)
### Adding User Logout
* we dont want to show data if user is logged out or do not have valid token
* ![image](https://github.com/user-attachments/assets/c9f0fa12-58bf-4c6e-8265-92a59f96969c)
* ![image](https://github.com/user-attachments/assets/61cbceb1-05ca-4847-a457-23aae909ff79)
* ![image](https://github.com/user-attachments/assets/82bbedcc-a109-4730-8ec8-7e3d605f0782)
* ![image](https://github.com/user-attachments/assets/6102aff2-d711-4bde-8685-97b53b00b9a6)
### Updating the UI based on Auth Status
* we want show the information if user is authenticated otherwise not
* we can use React Contex Api to store the token so that we can use other part of the application but we can also use React Route loader function on the root route for the same
* ![image](https://github.com/user-attachments/assets/f86da282-cc57-466d-8b77-1ecc17d9bced)
* ![image](https://github.com/user-attachments/assets/9f81322d-b915-4bd6-96b4-10385bcb1b82)
* ![image](https://github.com/user-attachments/assets/ac40c3f0-78f3-4df7-a2bd-df48125fcf35)
* ![image](https://github.com/user-attachments/assets/b58f5c19-e620-4205-92aa-4b7d272b7ee6)
* ![image](https://github.com/user-attachments/assets/1f5eeed1-f9b6-4bbd-a4fd-a210a39418a2)
### Adding Route Protection
* Problem: still we can go to the page directly from the URL which is not authenticated, so edit and new event route should not be enabled by default but it should be enabled based on user is logged in or not
* Solution: we can use Router loader function, which can check if token is null then redirect to somewhere else
* ![image](https://github.com/user-attachments/assets/80ecad91-9574-4d88-8620-6b9fccabf906)
* ![image](https://github.com/user-attachments/assets/6fa26c01-274a-401b-8a98-e7c82717e7a5)
* ![image](https://github.com/user-attachments/assets/531cf5a4-c861-4899-8d89-066448293bae)
### Adding automatic logout
* Problem: token expired in 1 hour but we never clear the token on frontend
* Solution: we need to submit the logout form programmatically in root useEffect function
* ![image](https://github.com/user-attachments/assets/6997732a-855b-4640-a175-c726fee7d235)
* ![image](https://github.com/user-attachments/assets/ac676c8a-3937-4504-97c3-6be33b11033a)
* Problem: Above solution still has a issue, that will be discussed next
### Managing the token expiration
* Problem: Above solution, if we login and leave it for 10 mins and load the page again, our timer will reset in useEffect, which is wrong
* Solution: we need to add expiration time in the internal storage along with the Token
* ![image](https://github.com/user-attachments/assets/26b12420-cc8e-47ca-8a57-4a3e6d42e360)
* ![image](https://github.com/user-attachments/assets/04e9c186-7393-42fd-a4f8-eec46d1c4eec)
* ![image](https://github.com/user-attachments/assets/dc70fa1d-e9ae-4a2d-95f1-74cf5a3ce5ee)
* ![image](https://github.com/user-attachments/assets/3f9606f2-adbc-4d41-9d2d-516b7d64e797)
* ![image](https://github.com/user-attachments/assets/eae24fae-7696-40d3-9b2a-e9e1db5e26ff)
* ![image](https://github.com/user-attachments/assets/4f90a5e5-106c-4ff8-bf62-7e883757884a)
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
