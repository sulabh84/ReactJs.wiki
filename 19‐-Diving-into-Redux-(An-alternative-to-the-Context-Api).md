### Overview
* ![image](https://github.com/user-attachments/assets/4ecbe1d4-4f30-4438-b907-ad379d6d94fd)
* ![image](https://github.com/user-attachments/assets/ac6c1e4a-fcdd-47ff-810f-3e47ffe516f9)
* ![image](https://github.com/user-attachments/assets/c2b03485-14bd-4fa1-97e8-c389977ec2a3)
* ![image](https://github.com/user-attachments/assets/eef3ee05-4366-47a3-943b-42c22d3f1a12)
* ![image](https://github.com/user-attachments/assets/f4b1bc76-3181-4c63-b390-bcd426945a6d)
### Redux vs React Context
* ![image](https://github.com/user-attachments/assets/66070cda-eeb2-4e7d-839b-c70ba9deaac0)
* ![image](https://github.com/user-attachments/assets/79fb7b9d-d0f8-4ab4-9d5b-a08aa76f4e66)
* ![image](https://github.com/user-attachments/assets/a9b6ad1f-0198-4a03-a640-7c5b9178d72b)
* ![image](https://github.com/user-attachments/assets/869bd9e5-9489-4eb0-bf67-12e8fdb6c56d)
* ![image](https://github.com/user-attachments/assets/b97d659b-3942-47fe-9c58-fbb75684b87c)
### How Redux works
* It has only one data store
* Component subscribe the data from data store but component never update the data store
* we use Reducer function to update the data in the data store
* ![image](https://github.com/user-attachments/assets/3d8ce9f9-697f-4e2f-8904-10990b230c73)
* ![image](https://github.com/user-attachments/assets/52388255-9a9c-4c98-9423-8918d8ba7897)
### Exploring The Core Redux Concepts
* create a new file redux-demo.js in an empty project
* ![image](https://github.com/user-attachments/assets/df514633-0d3d-46a9-8304-b48f0018130c)
* run below command using nodejs, this will generate package.json file
* ![image](https://github.com/user-attachments/assets/0065699b-a64b-4961-97ee-c5b0bbd2c285)
* ![image](https://github.com/user-attachments/assets/4e1c9f47-6435-489a-9112-07ad9fe15e86)
* ![image](https://github.com/user-attachments/assets/3b7c39db-8778-4445-84c0-a22d022a17c3)
* above command will install redux and its ready for use
* Now we need to create below elements
* ![image](https://github.com/user-attachments/assets/1f8ad25b-4940-43b6-ad56-77f210927229)
* create a redux store
* ![image](https://github.com/user-attachments/assets/998e4711-9080-4ff8-9f55-0d1c92ff7661)
* Reducer function will determine the state of a redux store
* ![image](https://github.com/user-attachments/assets/ea988415-796b-4394-befa-59f99ad4149b)
* ![image](https://github.com/user-attachments/assets/e09008f6-1806-4a59-a4e4-074d84c7d8cf)
* store.getState() will return the latest state of the data store
* ![image](https://github.com/user-attachments/assets/6e204048-d1d9-4672-99f3-0b8cfc4201bb)
* now run below command 
* ![image](https://github.com/user-attachments/assets/56d1e901-eb65-4ce6-a3f6-22ddb5e49a6c)
* Now we get an error
* ![image](https://github.com/user-attachments/assets/9027aec6-0817-4e4c-b68f-55b72399ecf9)
* Solution: we need to set default initial value
* ![image](https://github.com/user-attachments/assets/2d5a73b3-9036-4752-8dd4-df6c388fce47)
* if run again then it will not have any error but does nothing because we have not passed any action to act on, so lets pass an action
* ![image](https://github.com/user-attachments/assets/dec85aab-a307-4468-8bb5-2955ad4255d7)
* We can see now the counter is incremented
* ![image](https://github.com/user-attachments/assets/4daeb63a-5d75-4006-8a82-d0a869841f48)
### More Redux Basics
* now we can perform action conditionally
* ![image](https://github.com/user-attachments/assets/7319a9ea-dcb2-4a52-8708-426996242ce8)
* ![image](https://github.com/user-attachments/assets/5ec36c9d-b548-42ee-9e2e-cd5e432d30d6)
### Redux with React
* we need to install below 2 packages to work Redux with React
* ![image](https://github.com/user-attachments/assets/f81c7cc0-5554-493c-9160-7600edd89045)
### Creating Redux store for React
* create new folder store and a file called index.js
* ![image](https://github.com/user-attachments/assets/6ce06a66-f8df-4f00-81b1-14e835df4936)
* ![image](https://github.com/user-attachments/assets/6d5ec74e-db76-4177-a416-46e385435d7c)
* ![image](https://github.com/user-attachments/assets/9ee4ae75-693c-4338-b03f-10deae84dc9e)
### Providing the Store
* Now import the Provider from react-redux library in the parent js file
* ![image](https://github.com/user-attachments/assets/c06705c4-eee2-4b6e-a962-5e3e0d63b427)
* Note: Provider tag can be wrapped to any tag, not necessarily to the root but Redux data store only be available to the wrapped/child tags
* Now Provider does not know which store to use so we need to use our created data store
* ![image](https://github.com/user-attachments/assets/f1fd0a7f-2d6b-4eea-b564-8a1c969e8876)
* ![image](https://github.com/user-attachments/assets/7f4feb76-b599-43b5-a759-fbc107131477)
* Now all the child component can access the data store, change the value, pass any action to the data store
### Using Redux Data in React Components (Read data from data store)
* now to access the store we can use two different hooks called "useSelector" or "useStore"
* useSelector: is used to access a part of the data store, this will also create a subscription for the key used inside the component, so if the state of the key change in the data store, component will be reevaluated
* useStore: is used to access to the entire data store
* ![image](https://github.com/user-attachments/assets/b26000ed-3132-463c-ab4a-cfa35784589f)
### Dispatching Actions from inside the components
* we need to use "useDispatch" hook to pass the action to act on
* ![image](https://github.com/user-attachments/assets/f2fa53f0-bada-4c74-a5ff-7e9b75b72cd9)
* ![image](https://github.com/user-attachments/assets/a9483f51-fba8-494e-a226-8147bdb688ee)
* ![image](https://github.com/user-attachments/assets/00f71d63-016e-410b-b0ce-2f0ad4a06544)
### Attaching payload to actions
* we can send the data along with the action in dispatcher function
* ![image](https://github.com/user-attachments/assets/d849ec0c-9cda-4de9-bc13-ef7aacba5f83)
* ![image](https://github.com/user-attachments/assets/abf2a31f-4515-4406-b373-4412f8eb84c8)
### Working with multiple state properties
* lets add another property to the state for toggle to counter showcase
* ![image](https://github.com/user-attachments/assets/8bb4e1a3-9afa-4f3c-8093-76747acbbdbe)
* ![image](https://github.com/user-attachments/assets/a5dc9f80-59da-4186-98a4-60d64e689c83)
* ![image](https://github.com/user-attachments/assets/ad7a69b2-2bdf-497a-8cf5-df6a8163d523)
* ![image](https://github.com/user-attachments/assets/0530e5fa-4336-4f74-9d97-8e3686d7df3c)
* ![image](https://github.com/user-attachments/assets/cbec4993-995a-4820-b371-e9d62c1f21fa)
### How to work with Redux State Correctly
* reducer function will always override the last state with the newly calculated state
* we should never mutate the existing state, like below is absolutely wrong to use though it works
* ![image](https://github.com/user-attachments/assets/dd366cef-fb23-4ba2-9567-834183c8a9fe)
* even below code is wrong to use because we are mutating the last state 
* ![image](https://github.com/user-attachments/assets/44a91f83-9c94-4dc5-83dd-7985556b38e7)
* If we mutate then it will lead to bugs and it will very hard to identify
### Redux challenges & introducing Redux Toolkit
* Issue 1: actions should not be mistyped and in bigger projects it is very hard to maintain actions as a strings
* Issue 2: Bigger the state object is, harder to maintain and update and reducer function will be bigger and bigger, will become unmaintainable
* ![image](https://github.com/user-attachments/assets/9c53605b-e34f-40bc-bad0-01fee562f88a)
* ![image](https://github.com/user-attachments/assets/2051db1a-c780-4a8d-95c6-aa651f627b23)
### Adding State Slices
* install redux toolkit 
* ![image](https://github.com/user-attachments/assets/341479b8-5769-4434-b44e-5fd08f445040)
* createSlice is more powerful than createReducer
* we are allowed to mutate the state, actually we should not do it but redux toolkit make sure to create new state every time even if we mutated the state in slice (Redux tookit uses an internal package called "immar" which does the cloning"
* ![image](https://github.com/user-attachments/assets/ab94b008-5ade-4e77-88b2-2a250f622ecf)
* ![image](https://github.com/user-attachments/assets/9e3cd5de-14c4-4207-8886-227768f95a2a)
* ![image](https://github.com/user-attachments/assets/284f195b-1735-4ef5-9cad-72a7a9e2dc08)
* ![image](https://github.com/user-attachments/assets/c9865e3e-2d69-44cb-97ac-f6a2cba503bb)
### Connecting Redux Toolkit State
* ![image](https://github.com/user-attachments/assets/fbc77fa6-9180-4a4e-bceb-c302b191a679)
* ![image](https://github.com/user-attachments/assets/389e7fa5-7d53-4a84-8d40-ecd239263cbc)
* Problem: we are only able to provide single reducer but if there are multiple reducer based on multiple slice
* Solution: we can use configureStore function which can merge multiple slices
* ![image](https://github.com/user-attachments/assets/6a87d0b4-2775-4187-9f56-f0903accd907)
* here we can pass an object for reducer key where object will have any key name and the reducer function
* ![image](https://github.com/user-attachments/assets/a3ab54ca-88e5-413b-8622-7a1412d71b26)
### Migrating everything To Redux Toolkit
* slice has a key called actions and that will have all the action methods we defined inside the slice
* ![image](https://github.com/user-attachments/assets/46b8a155-9634-4b68-bbd6-767d0819b9cd)
* ![image](https://github.com/user-attachments/assets/765033f5-c65a-4f53-a919-914f4f7d5df0)
* ![image](https://github.com/user-attachments/assets/e3e0c798-ae31-4ff0-94bf-93f67ec0b4e4)
* ![image](https://github.com/user-attachments/assets/d2e8406c-ea32-4ae2-b9de-f5c2a7008a06)
* ![image](https://github.com/user-attachments/assets/3951f04d-e442-411d-ab85-fe6015acfff8)
* how to pass a value to the action, for this we can pass a value to the reduce function and redux toolkit will add a key called payload and attach the value passed to the reducer function
* ![image](https://github.com/user-attachments/assets/27728fee-e48a-499a-9b08-5b013a0f2e47)
* in below reducer function we need to use action.payload key which created by redux toolkit
* ![image](https://github.com/user-attachments/assets/727aafe9-5a4d-4ef2-99cf-d257b720f456)
### Working with multiple Slices
* example: user authenticated could be one of the state that we could use
* ![image](https://github.com/user-attachments/assets/14cd0dbd-de86-4c8c-b2c4-5bc341816a2e)
* Note: with multiple slices still we need to call configureStore only once, so in below both the reducer will be merged at runtime
* ![image](https://github.com/user-attachments/assets/021f4c45-e7c9-4e37-a506-c21d2e0cbed0)
* ![image](https://github.com/user-attachments/assets/27cacacf-2d0e-4274-8512-f905748a7672)
* ![image](https://github.com/user-attachments/assets/47a4b576-0896-4193-a851-83ca45058090)
* ![image](https://github.com/user-attachments/assets/fd41cee3-8859-437d-bebb-126b24857a5b)
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
