### Overview
* ![image](https://github.com/user-attachments/assets/52709b5e-1c73-4b77-b6b2-339629bf5e58)
### Why & What
* ![image](https://github.com/user-attachments/assets/6ad3a86f-aa0d-45db-b9aa-fbf8923534c1)
* ![image](https://github.com/user-attachments/assets/1ad9f8a2-c5de-4529-90dc-b2bf1d2b9a18)
* ![image](https://github.com/user-attachments/assets/53df736c-59e0-4b7e-85b3-3d4cd3a19dcc)
### Understanding the Technical setup & involved tools
* ![image](https://github.com/user-attachments/assets/c0da8741-c0f9-4033-abc9-6b63c072be48)
* Testing library part of the project
* ![image](https://github.com/user-attachments/assets/e05fb236-c48d-45fa-982b-742628e8485c)
### Running First Test
* Two important file, first is setupTests.js and App.test.js
* ![image](https://github.com/user-attachments/assets/45eb8a2e-c2d8-4222-99b1-366080b73f03)
* ![image](https://github.com/user-attachments/assets/bbcd2670-8cf2-4ead-84e4-4626e7e3218e)
* ![image](https://github.com/user-attachments/assets/58e39d1f-b5af-40cd-a767-49e88f437546)
* How to run this test? for this we have "react-scripts test" inside package.json
* ![image](https://github.com/user-attachments/assets/aa49557a-2831-4927-9c5c-58ad108dbe82)
* ![image](https://github.com/user-attachments/assets/d607d068-f452-4307-9237-c9c14d59826f)
* ![image](https://github.com/user-attachments/assets/21ac85a2-2db3-404d-bdc1-8d9f1056add3)
* above will run all the test which ends with <component-name>.test.js
* ![image](https://github.com/user-attachments/assets/49c2cee1-3d01-409d-bce6-0fb42cf59394)
### Writing our First Test
* File to be tested
* ![image](https://github.com/user-attachments/assets/2eab943f-24e8-43d1-b09d-bf05f6cd2380)
* ![image](https://github.com/user-attachments/assets/4708c79d-54bc-4c15-aac1-0ac69c433527)
* Test File
* screen: is used to access the virtual DOM which is created by the test framework
* ![image](https://github.com/user-attachments/assets/12f57a62-e5ec-47c5-a4fe-c0f3d555e0ea)
* ![image](https://github.com/user-attachments/assets/8e8ea340-a3ca-4455-9a45-32f9e0e4ac2f)
### Grouping Tests Together With Test Suites
* ![image](https://github.com/user-attachments/assets/924ee834-e4de-482d-91a3-3d5ecbf2dbd4)
* Test Suites: To group the tests using "describe()"
* ![image](https://github.com/user-attachments/assets/5dc00f89-ca98-45e5-929e-ea0725ae1bfe)
### Testing User Interaction & State
* ![image](https://github.com/user-attachments/assets/f3c00be1-2213-474e-95a2-a654e679b5a2)
* ![image](https://github.com/user-attachments/assets/4cc20b5b-0969-4a5f-a23d-4189eaad4983)
* to click a button we need will "user-event" library
* ![image](https://github.com/user-attachments/assets/61296556-2200-43f1-8570-e526c88230f0)
* ![image](https://github.com/user-attachments/assets/f20b4d40-e9d2-4b74-8653-eeef2c06c340)
* ![image](https://github.com/user-attachments/assets/3ef0606e-f8e8-4184-8a0e-ca0761bbad08)
* ![image](https://github.com/user-attachments/assets/ed9f474c-7e3a-4df1-b03d-e5a6e493b2d4)
### Testing Connected Components
* ![image](https://github.com/user-attachments/assets/1afa0492-5ec3-49c3-84c2-4bec6fdcf603)
* ![image](https://github.com/user-attachments/assets/d12914d8-2913-4d29-a0f2-e140fc74c7a4)
* so the earlier test still work because test framework will also load Output component as well
### Testing Asynchronous Code
* ![image](https://github.com/user-attachments/assets/e638d32a-a4aa-4ab3-a768-03411cafbb71)
* ![image](https://github.com/user-attachments/assets/4db1e562-76b2-4b83-9623-e430ebbc42f5)
* ![image](https://github.com/user-attachments/assets/17f0bf7c-cb99-449b-8d1b-d1e4e992fcf0)
* Problem: we get an error that "listitem" not found
* Cause: it happen because "listitem" will be loaded once the http call done in the useEffect method but test run immediately and does not found the element
* ![image](https://github.com/user-attachments/assets/2b8e1680-9c66-42a3-b443-7cc12ba399da)
* Solution: we can use "findAllByRole", this query will return a Promise, so react screen will wait for the promise to succeeded
* default it will wait for 1 second otherwise we can change it by passing extra params
* ![image](https://github.com/user-attachments/assets/4787432d-efe4-46a6-b006-e9be6decac68)
* we need to add "async" keyword on the function so that we can use await on the Promise
* ![image](https://github.com/user-attachments/assets/1d597228-ebfa-4603-a27c-22b4d0cb90c0)
* ![image](https://github.com/user-attachments/assets/8a1829ed-80a4-4e0c-9705-4c0aff7b0cdf)
### Working With Mocks
* Problem: Above test still not great because we are calling real HTTP request from the test case where it should be mocked
* ![image](https://github.com/user-attachments/assets/7282a514-f4f6-447b-8b99-ac66b2b46ff8)
* Solution: we need to mock the http call, we need to mock the fetch function using "jest.fn()"
* ![image](https://github.com/user-attachments/assets/c4d22b06-f94b-4ecc-850d-cbd9fac3800e)
* ![image](https://github.com/user-attachments/assets/0e954259-7f8d-4a9b-ac0c-25a1eec388f1)
### Summary & Further Resources
* ![image](https://github.com/user-attachments/assets/ad7f3cce-4e85-4027-bef7-e92a2284ea1b)
* Jest: is a general javascript testing tool, not just written for React
* We dont need to do the setup in React App because create-react-app tool do the setup already
* ![image](https://github.com/user-attachments/assets/9c6c7208-2698-4cee-a1de-65216bf7ac2e)
* We can also check Rest Testing library
* ![image](https://github.com/user-attachments/assets/10edc8de-5ba9-4c4e-92f4-b8968567433f)
* ![image](https://github.com/user-attachments/assets/66c619df-d471-4e0a-a1a6-32593bc90525)
* we can also install extensions, default there are many extesion available but we can install others as well like react-hook-testing-library
* ![image](https://github.com/user-attachments/assets/2b967c57-5cc3-4173-8301-060a034935fe)
* To test custom hook functions
* ![image](https://github.com/user-attachments/assets/455cac67-ae91-4716-b5db-cb273834f78c)
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
* sdfsdf
* sadfa
