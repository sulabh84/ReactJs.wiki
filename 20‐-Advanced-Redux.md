### Overview
* ![image](https://github.com/user-attachments/assets/6f15b12e-064e-43da-b7b2-8b1a23948a47)
### Redux & side effects (and Asynchronous code)
* ![image](https://github.com/user-attachments/assets/9a3d52e3-7a5d-491b-85b7-ff6c5ccdbbcf)
### Redux and Async Code
* ![image](https://github.com/user-attachments/assets/7debd6fd-5727-4881-8506-a5143dbcb2c9)
* ![image](https://github.com/user-attachments/assets/de6213dc-d578-4b65-955c-ceed42d168f7)
### Where to put our logic
* ![image](https://github.com/user-attachments/assets/fade2fc4-4c04-4429-a964-bb75382c94d0)
### Using useEffect with Redux
* Problem: We need to sync the data with backend api call then we can not write backend api call in reducer because that is bad, example: we have added products in the cart and that we want to sync with backend database
* Solution: useEffect with Redux, we can use useEffect in App component (root component) and call backend api to sync the latest state of the redux with backend api
* ![image](https://github.com/user-attachments/assets/21aa8a0d-82b0-4cc5-a87e-31516dd94ce2)
* There is a problem with above approach
* ![image](https://github.com/user-attachments/assets/1c65ba25-9b3c-44e9-9283-fc5de5a3edd8)
### Using an Action Creator Thunk
* ![image](https://github.com/user-attachments/assets/fd586704-72ec-4b1d-84ed-e341d4ceac53)
* ![image](https://github.com/user-attachments/assets/08eabdb5-6856-4e68-a37d-121102186f42)
* ![image](https://github.com/user-attachments/assets/90086133-20c1-405a-a678-79ee30407ee0)
* ![image](https://github.com/user-attachments/assets/0e8f4176-b948-4644-b5e0-9c94f4711b4b)
### Getting started with fetching data
* ![image](https://github.com/user-attachments/assets/80787e9e-a530-4e5b-9fc7-e44f44f081cc)
* ![image](https://github.com/user-attachments/assets/70cabfec-03b6-490e-8817-4585589ec146)
* ![image](https://github.com/user-attachments/assets/9515966c-db94-416f-b519-cffdba44a6f0)
### Exploring the Redux DevTools (Redux Debugging)
* Makes debugging Redux code easier
* ![image](https://github.com/user-attachments/assets/b35331f9-0ab1-4f27-9d27-27d6be12fb0c)
* ![image](https://github.com/user-attachments/assets/45b7968b-b8e5-4d29-adee-5967ba4911d4)
* ![image](https://github.com/user-attachments/assets/72640c3e-8a21-43d7-a700-87d88b08f388)
* ![image](https://github.com/user-attachments/assets/4e4c91cd-2604-4e88-9f56-f10de051f83f)
* ![image](https://github.com/user-attachments/assets/cdc48dc6-bb7e-4230-bd3b-1b7b2fff5e55)
* ![image](https://github.com/user-attachments/assets/f2fc9c30-92c8-4a79-880e-dff26d36740b)
* or below option to check Redux DevTools
* ![image](https://github.com/user-attachments/assets/60c3a859-8b35-4ec7-bc87-8dfc043c592a)
* ![image](https://github.com/user-attachments/assets/776ba628-acf8-42de-95dd-74292d27f98f)
