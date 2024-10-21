### Overview
* ![image](https://github.com/user-attachments/assets/4be80657-07cb-4ab8-a941-9ac46f5fa08b)
### Managing user input with state (two-way-binding)
* below component can be simplified using Refs
* ![image](https://github.com/user-attachments/assets/6c63f431-02de-46ff-9e16-aa1cfd3e3f10)
### Introducing Refs: Connecting & Accessing HTML Elements via Refs
* ![image](https://github.com/user-attachments/assets/4436ec5a-330c-4dd4-8664-68b53d9a61b2)
* ![image](https://github.com/user-attachments/assets/8f33b643-f112-4c91-bbc3-acad04d22dc4)
* exercise 
* ![image](https://github.com/user-attachments/assets/623eb461-e8dd-4e26-86f3-4c1ebdbcdb41)
### Refs Vs State Values
* whenever the Ref changes component function is not reevaluated whereas whenever State changes the component function is reexecuted
* ![image](https://github.com/user-attachments/assets/4c4c595b-47ab-4146-aa6d-e3ed2edc077b)
* We can use Refs for timer variable which is shared by multiple methods, we can use Ref in case we dont want a value to be reset on component reevaluation
* ![image](https://github.com/user-attachments/assets/59b6fbc4-49b4-42e2-b61b-64c441ee39a1)
### Forward Refs to custom components
* we can not pass Ref directly from one component to other component, browser will throw error, so we need to use forwardRefs
* forwardRef will pass "ref" parameter as second parameter to the wrapped function
* ![image](https://github.com/user-attachments/assets/d784adbb-e942-40cf-979f-34c2e177e069)
* ![image](https://github.com/user-attachments/assets/d536e0f2-82fe-4ce6-bd18-bfd0f7dbb862)
* ![image](https://github.com/user-attachments/assets/f68668b5-bdf1-4149-a2db-73bfac0ef4d3)
### Exposing Component Api via useImperativeHandle Hook
* with forwardRef we dont know which type of method we need to call on Ref until we go check the code, and it can break easily if another developer change the tag to something else on which we used Ref
* UseImperativeHandle hook should be use along with ForwardRef and mostly it should be avoided until required
* ![image](https://github.com/user-attachments/assets/2da0758f-db28-4268-9256-45894b5d7cb2)
* ![image](https://github.com/user-attachments/assets/220e4099-9bb5-4d94-a28b-be8a1fdbf4cb)
* show time remaining in the app, nothing special apart from "setInterval" function
* ![image](https://github.com/user-attachments/assets/6d131991-6055-4ce3-a8aa-5a509f2f1172)
### Introducing & Understanding Portals
* we can move some element in the html dom via Portals like dialog is coming on the place where it was triggered but it is good to move it upper layer so that some styling issue will not be there and code is more readable
* ![image](https://github.com/user-attachments/assets/25b22d1b-ee9b-4dbe-8888-b686fa2b5270)
* now lets change the below code with Portals, to teleport the below code somewhere else in the DOM
* ![image](https://github.com/user-attachments/assets/7ce78f70-5097-4d45-acaf-5097f94be3e3)
* we want to teleport the dialog to the div with id model
* ![image](https://github.com/user-attachments/assets/db8abda7-9159-4415-95ae-3fceed84003b)
* ![image](https://github.com/user-attachments/assets/8ae5a52b-b451-4b8a-b6ed-10f3c11e76a6)
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
