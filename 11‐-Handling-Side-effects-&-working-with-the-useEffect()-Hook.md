### Overview
* ![image](https://github.com/user-attachments/assets/24299458-cd9d-4514-b7f3-34444537c988)
### What is a "Side Effect"?
* ![image](https://github.com/user-attachments/assets/3476e48b-d987-479e-87e5-ed330200690e)
* example: below code, the geo-coordinates will take time to load and page will load immediately which will have a side effect
* ![image](https://github.com/user-attachments/assets/2836d53d-f690-492d-a89a-92514690ee23)
* so we can use useState to update the page when data available
* ![image](https://github.com/user-attachments/assets/fa52dcfc-58e2-46d7-b6af-6b77b4e05e29)
* But it also has a flaw, if we get the geo location then we load the component again that will trigger to fetch the geo-location again so there an infinite loop
* So, we need to use useEffect Hook to solve this problem
### Using useEffect for Handling Side Effects
* useEffect function will not return any value
* first parameter: function with the code which has side effect
* second parameter: array of dependencies
* Note: useEffect function will only run after the execution of the entire component
* ![image](https://github.com/user-attachments/assets/65076fc4-0d4c-4cc0-b59e-4539157977e7)
* Note: useEffect function can run again if any of the dependency change but in above example, we passed empty array, so dependency to run the useEffect method to run again
* useEffect can be used directly inside the Component function but not inside nested function or if conditions
* If we dont have dependency array then on every component re-execution, useEffect function will run, so again infinite loop
### Not all side effect need useEffect
* It is not a good practice to use useEffect heavily because it will run every time the component is executed
* Below function will store the data in browser storage
* ![image](https://github.com/user-attachments/assets/9fad029c-5838-4952-806d-2432ea07b479)
* This also has side effect but we dont need to use useEffect because it does not create infinite loop or do not need to be executed after the component execution
### Understanding Effect Dependencies
* ![image](https://github.com/user-attachments/assets/4b62c29a-c409-4ae3-8fa4-2243594590cc)
* In below example we need to provide dependency because we are using open prop which can change and that should trigger useEffect to re-run
* ![image](https://github.com/user-attachments/assets/33bbcdd5-d20d-450c-875c-a5061e382756)
* add open to the dependency to resolve the issue
* ![image](https://github.com/user-attachments/assets/504fcbf8-95e2-4ec5-affa-7a6d92e2d12f)
### The useCallback Hook
* Problem: function can not be used as dependency of the useEffect function, it will create infinite loop because every time component is reevaluated, inner function will be created again and functions are objects in java script. In below code, there will be infinite loop because of onConfirm function which is passed as parameter to a function
* ![image](https://github.com/user-attachments/assets/b2d4646d-c516-4be1-89b9-713e8a6e16c4)
* Solution: useCallback hook
* ![image](https://github.com/user-attachments/assets/2f2ab325-0ad2-499b-90a0-ec64baafc478)
* So here "handleRemovePlace" will not be recreated again once the component reevaluated but it will stored in-memory and reused again on component reevaluation
* ![image](https://github.com/user-attachments/assets/2ce5f7ff-aefd-484c-90a7-74a1a34b8121)
* another use of useEffect hook
* ![image](https://github.com/user-attachments/assets/d535dd91-ee02-40c9-beaa-7f2ac548001f)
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