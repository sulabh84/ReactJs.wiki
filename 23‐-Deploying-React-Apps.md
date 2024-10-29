### Overview
* ![image](https://github.com/user-attachments/assets/12f3dee6-a7c4-4f97-8eed-e78e47d98fb4)
### Deployment steps
* ![image](https://github.com/user-attachments/assets/78477481-5a75-473d-9a84-66d12f202642)
### Understanding Lazy Loading (Optimizing the code)
* ![image](https://github.com/user-attachments/assets/ab5b77cc-1051-4621-bf8a-ad4d884529a9)
* Basically before loading a component, react need to resolve and load all the imports, so that mean browser need to load all the things before show anything on the screen
* Solution: load certain component as we need not on the start
### Adding Lazy Loading
* lets say we want to lazy load the BlogPage
* ![image](https://github.com/user-attachments/assets/e8fb3ce1-65f3-44c0-8c58-e2ce7e7ee3a5)
* first: we need to remove the above import
* ![image](https://github.com/user-attachments/assets/5112aa13-79a3-40dd-ba56-34af22db2289)
* Second: loader function to be changed to lazy loading
* ![image](https://github.com/user-attachments/assets/4dc47792-4d8f-4ad2-8334-99450497552e)
* ![image](https://github.com/user-attachments/assets/e5796b2e-e066-4af7-a150-c52dc65fda6f)
* Third: Load BlogPost component lazily
* ![image](https://github.com/user-attachments/assets/208ec1a4-5d81-44f6-ae36-8777bf4f8204)
* ![image](https://github.com/user-attachments/assets/98552553-cd5f-4ad9-857c-84fe903db080)
* ![image](https://github.com/user-attachments/assets/3f6c8a89-f479-40ad-9141-800c0c5a0e41)
* ![image](https://github.com/user-attachments/assets/9dcca5fe-48dd-4bcd-988e-7c1102de48f0)
* ![image](https://github.com/user-attachments/assets/1bd45c6c-970e-4445-945e-5d4a701cae91)
* ![image](https://github.com/user-attachments/assets/00d5a08f-f180-42e2-beb2-9a46ef549921)
### Building the code for production
* ![image](https://github.com/user-attachments/assets/b8fdb4e8-58af-4225-aacb-0933d8fa9d01)
* this creates a build folder inside the project
* ![image](https://github.com/user-attachments/assets/a8f6e539-379d-442d-b26b-9bde9ff7340b)
* Now content of the build folder that needs to be uploaded
### Deployment Example
* ![image](https://github.com/user-attachments/assets/78e10b4b-c6ce-4622-990a-467873e99b8e)
* ![image](https://github.com/user-attachments/assets/dfec44ea-e3be-4e01-8eef-8fc2249cc91a)
* ![image](https://github.com/user-attachments/assets/02e20e1c-c1b8-42ee-b8bd-759c3b5f252f)
### Server-side routing and required configuration
* we used Single page application and for route navigation we used react-router-dom package which does "client-side" routing not server-side routing
* ![image](https://github.com/user-attachments/assets/d74948e6-b1ca-469f-8438-5569c65cd3c7)
* Here firebase ask for single page application while deploying app 
* Basically firebase send all the request to /index.html because we said firebase is that our app is single page application
* ![image](https://github.com/user-attachments/assets/2f463a42-b748-42e4-89a0-16f90345c99c)
* Note: for other static server provider, we might need to configure all request to /index.html manually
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
