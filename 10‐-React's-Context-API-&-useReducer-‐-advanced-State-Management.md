### Overview
* ![image](https://github.com/user-attachments/assets/3f0f3d2e-7102-4062-a1e0-1dc0bc3cf00d)
* ![image](https://github.com/user-attachments/assets/294009f4-6db8-4551-8ef4-6f2a74bcf3fc)
### Introducing the Context API
* ![image](https://github.com/user-attachments/assets/a05f9047-db9c-420b-8b68-92676aac5f5c)
### Creating and providing the Context
* create new file shopping-cart-context.jsx
* ![image](https://github.com/user-attachments/assets/abee9652-3023-4aa4-9793-f71423505be6)
* creating ta "context" with default object value
* ![image](https://github.com/user-attachments/assets/a5100298-1382-4033-b775-cc7d9616c653)
* import the Context to App component
* ![image](https://github.com/user-attachments/assets/6d044aac-1d66-45da-8892-df681d8af76d)
* wrap all the component logic with "CartContext.Provider" component, provider is provided by React
* ![image](https://github.com/user-attachments/assets/e34fced3-6406-4cf6-aa1b-be5532ce7a79)
### Consuming the Context
* we are going to replace "item" to context item
* ![image](https://github.com/user-attachments/assets/1200afdf-19ed-42cf-97e1-6eeae8ad4c19)
* first import the "CartContext" component
* second import "useContext" hook, it allows to use context value inside a component
* ![image](https://github.com/user-attachments/assets/4e66abc7-d93d-4995-be98-48621ebd78e2)
* before use, we need to make the connection with context and useContext
* ![image](https://github.com/user-attachments/assets/ce9fb7db-6ec2-4285-b601-07057112f8e9)
* now we can use it
* ![image](https://github.com/user-attachments/assets/137bc8b8-16e2-4e76-a893-07a48ccaec7e)
* above will not work, because we need to provide default value while using context tag
* ![image](https://github.com/user-attachments/assets/15510e67-4c17-455a-8e98-2cba29348694)
### Linking the Context to State
* below we are using item as an array in useState 
* ![image](https://github.com/user-attachments/assets/8a7f5344-a447-4d10-bd4e-97c1e326d7c3)
* we can use this state in context value, change below 
* ![image](https://github.com/user-attachments/assets/a1dd5332-3f92-4522-96c7-8e3e9c61d747)
* change to
* ![image](https://github.com/user-attachments/assets/6e2cb29e-6e26-497c-a0d3-bc041931e4d9)
* but we need to use the state inside the context for not only read the value but also update the state value, so to do that we need to create an object with state item and handler function that will update the item
* ![image](https://github.com/user-attachments/assets/cfe6523e-f194-414b-a886-7eedce6da452)
* also update the handler function to default context value so that we can get suggestion in IDE when we use "." on context object 
* ![image](https://github.com/user-attachments/assets/847416b9-8b79-4935-a80a-b4eff98a0231)
### A different way of consuming Context 
* Context component provide another child component called "consumer" which can be used to read the value from the context
* to use it we need to override a function what will have context as a parameter and it will return the html code
* Note: this is not the standard approach to be use since this is very lengthy
* ![image](https://github.com/user-attachments/assets/70f1298f-43ac-45d2-9781-d33b6ea1e2f1)
### What happen when Context value changes?
* if we use value from Context and if value change then the component will re-executed 
* if any useState hook changes inside the Context then Context is also reevaluated 
### Outsourcing Context & State into a Separate Provider Component
* App component not need to handle all Context related data because App will be bulky 
* we can write another component with Context file, which can provide all methods to read or update context
* ![image](https://github.com/user-attachments/assets/4f5e62d6-985f-4e5f-a5ee-b3c4df2a6d8f)
* ![image](https://github.com/user-attachments/assets/e29d91ed-5fa9-45d6-923c-8f36c100ed6d)
* now we can use this component
* ![image](https://github.com/user-attachments/assets/28ec9099-bf88-4acb-b322-ca02124e2533)
### Introduction to useReducer Hook
* another State management technique in React like useState
* ![image](https://github.com/user-attachments/assets/c66f04b5-95df-49ff-b79a-d4e14b9f02e7)
* ![image](https://github.com/user-attachments/assets/997ff5f1-f229-49bb-932d-5a90be87937c)
* useReducer will give exactly two elements like useState, first is state and second is dispatch function which is used to dispatch actions which will then be used by useReducer hook.
* ![image](https://github.com/user-attachments/assets/f4659280-3faf-4eda-832f-931a1da3d755)
* ![image](https://github.com/user-attachments/assets/9bb96d2b-ec36-4228-82b3-c5561053f98b)
* Now we need a reducer function, useReducer function need dispacher function and default value as parameter
* ![image](https://github.com/user-attachments/assets/177fcaa0-dad7-47a6-aa6f-dab188eff7c4)
* Now use the shoppingCartState, just like useState variable
* ![image](https://github.com/user-attachments/assets/e31fea1b-24e5-44f7-be7b-adc04bb0ec55)
### Dispatching Actions & Editing state with useReducer
* ![image](https://github.com/user-attachments/assets/0eff9616-ddb1-42b8-b63c-d0602fe3564a)
* ![image](https://github.com/user-attachments/assets/1c8df226-cd27-40b3-975a-efd39d9b2ab7)
* ![image](https://github.com/user-attachments/assets/7dacbd1f-5695-4fdf-a1f0-15034a8e8865)
* ![image](https://github.com/user-attachments/assets/b9e8ae0d-54e2-4e96-bc39-6f8ee706cfcc)
* ![image](https://github.com/user-attachments/assets/9293d225-bed9-4efa-91b7-5557a8597637)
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
