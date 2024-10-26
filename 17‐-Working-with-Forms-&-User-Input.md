### Overview
* ![image](https://github.com/user-attachments/assets/3ca4d1df-645b-4e65-acd5-84fa46adb680)
* ![image](https://github.com/user-attachments/assets/1fb86a8d-a062-4e23-a305-0abbad38b2ef)
### Handling Form Submission
* "htmlFor" property is defined in react like "for" in html 
* ![image](https://github.com/user-attachments/assets/9ba2c012-ab55-4496-a1a1-f41a77454580)
* ![image](https://github.com/user-attachments/assets/817eafb9-8553-49b6-9d9c-9a1b77ca2b06)
* ![image](https://github.com/user-attachments/assets/922d8cd2-b8c7-46cf-8eb3-654cb010a4c0)
* ![image](https://github.com/user-attachments/assets/646dcf52-1622-446d-acc9-0641ce1920fa)
* Note: Above does not work, it actually call the function and refresh the page
* ![image](https://github.com/user-attachments/assets/a2f26b8f-26e3-4906-993f-22db255bc57e)
* ![image](https://github.com/user-attachments/assets/80de9762-3447-4e80-9bb5-0437aee3c529)
* Solution 1: we can add type="button" because default type="submit", this will not submit the form but works as simple button
* ![image](https://github.com/user-attachments/assets/65b75615-d585-4888-bfad-abff243d7cbb)
* Solution 2: remove onClick from button tag and add onSubmit on Form tag
* ![image](https://github.com/user-attachments/assets/546204d6-b675-40b9-9c91-26599775cb53)
* ![image](https://github.com/user-attachments/assets/b6ce730b-05a0-4c5d-8c10-6231eb3e0a1e)
* Note: event.preventDefault() will not use browser default behavior to submit the form, in production app we need to submit the form to some backend website
* ![image](https://github.com/user-attachments/assets/e6e3a7bc-c10f-445d-a450-ce181781a2a1)
### Managing and getting user input via state & generic handlers
* ![image](https://github.com/user-attachments/assets/62670a9b-9359-4e67-823a-9dd9ed23243e)
* ![image](https://github.com/user-attachments/assets/98d054b2-7b17-489b-9290-84138a3088dd)
* ![image](https://github.com/user-attachments/assets/ee2f7de3-e001-40bc-b81e-1e7190ee54a1)
* ![image](https://github.com/user-attachments/assets/76918361-2121-49a0-8f88-de0c62931ea4)
* Problem: Above approach will require lots of useState for each field which is too much to handle
* Solution 1: use Generic single useState for all the fields
* ![image](https://github.com/user-attachments/assets/0b730606-b833-4d90-8d10-32109c5c5750)
* ![image](https://github.com/user-attachments/assets/b3a2f2f9-a375-4ad4-b3fc-e0f4d5acaaec)
* ![image](https://github.com/user-attachments/assets/38b0a07b-2573-4504-a873-12569339a9f9)
* ![image](https://github.com/user-attachments/assets/a54fd6d8-d1a4-4847-bbce-df34354a2623)
### Getting User Input via Refs
* ![image](https://github.com/user-attachments/assets/009947c7-60dc-4f38-a1ee-e4ac414d0933)
* Problems: reset value is tough and we might end up using lots of Refs based on the fields on the form
### Getting Values via FormData & Native Browser APIs
* FormData browser buildin function
* ![image](https://github.com/user-attachments/assets/13d81d9e-50ef-4ae8-a954-f95a75668d53)
* Note: to get the value from FormData, each element in the form should have name property defined
* ![image](https://github.com/user-attachments/assets/df9e8d1c-3949-4960-9470-c5d09a2188de)
* ![image](https://github.com/user-attachments/assets/60e5890d-eca9-45ac-a9a3-e90e15316aab)
* Problem: if we use get method then we need to write lots of code for each element in the form
* Solution: use Object.fromEntries(fd.entries()) method which will allow to access all element of the form, below will give an object with all key value pair
* ![image](https://github.com/user-attachments/assets/81612f9e-9611-4e02-9627-f312209d0493)
* ![image](https://github.com/user-attachments/assets/68633be0-9c2e-43ff-9326-404e28d0aca8)
* Problem: we did not get the group of check boxes values
* Solution: use fd.findAll(<checkbox-group-name>)
* ![image](https://github.com/user-attachments/assets/88bd7a58-6484-4893-9e5a-2a59479b47d0)
* ![image](https://github.com/user-attachments/assets/47f01c13-b7af-471b-9386-ae11e630ab3a)
### Resetting Forms
* ![image](https://github.com/user-attachments/assets/888dcde6-cefa-4821-b27c-c4cdaa70216d)
* Above way is create a button of type "reset" which will reset the form, another type is programmatically reset the values
* ![image](https://github.com/user-attachments/assets/3afa79e3-4b7a-42eb-b1ab-facaa9981645)
* or use event object to reset the fields
* ![image](https://github.com/user-attachments/assets/205902d5-78a4-4b41-a47b-24c0943f6855)
### Validating Input on Every keystroke via state
* ![image](https://github.com/user-attachments/assets/3d3ba642-413f-4b04-b103-989a6dd81384)
* Problem: above one start showing as soon as user type and does have chance to enter valid email
* Solution: validate on lost focus
* ![image](https://github.com/user-attachments/assets/a029f0dd-7673-4969-9089-e96153448422)
### Validating Input on Lost focus (Blur)
* ![image](https://github.com/user-attachments/assets/785fea1b-7230-424c-8c5e-5cd58c629258)
* ![image](https://github.com/user-attachments/assets/6d6847d7-72f3-44cd-832c-f86f284b1fba)
* ![image](https://github.com/user-attachments/assets/a64e4bea-d168-4eb5-95f1-46ae7cdf668c)
* ![image](https://github.com/user-attachments/assets/eb734060-8659-4ffa-af86-5f905d52dda1)
* ![image](https://github.com/user-attachments/assets/47228230-c500-4d34-ab40-3f869afe551c)
* We can also validate on form submission
* ![image](https://github.com/user-attachments/assets/47f631c5-598d-41d0-be1f-f7deef7fe200)
### Validating Input Upon Form Submission
* ![image](https://github.com/user-attachments/assets/05a28f09-ff4e-47ac-af9f-a5e398449ccd)
* ![image](https://github.com/user-attachments/assets/e19a5cf1-5d82-44a5-b3a1-1d55d871974c)
* ![image](https://github.com/user-attachments/assets/9342ab54-b25f-4ecb-8119-e25c2f30c21f)
### Validating Input via Built-in validation props
* we can use html form validation like "required"
* ![image](https://github.com/user-attachments/assets/bd436b50-3b6c-46ae-87b1-1cec43cd6ceb)
* Note: if type='email' and 'required' property used then on form submission validation will be perform like email should not be null and it should be valid email
* same we can use for type='password' like 'required' & 'minLength'
* ![image](https://github.com/user-attachments/assets/ea3194f8-de2b-4b87-92b6-c83d73dfbb28)
### Mixing Custom & Built-in Validation Logic
* check like password and confirm-password should match, we need to use custom validation
* ![image](https://github.com/user-attachments/assets/35dd2c50-6e51-47e6-9f02-da47e64da12c)
* ![image](https://github.com/user-attachments/assets/6c1f5e8f-65a2-4d8c-b7d2-7460d276d07b)
### Creating a Custom useInput Hook
* ![image](https://github.com/user-attachments/assets/53123249-b0f0-476d-bbc9-534b83b027f9)
* ![image](https://github.com/user-attachments/assets/b66f6b61-9281-42ee-9d10-0bcfe19ee7c9)
* ![image](https://github.com/user-attachments/assets/364a531a-2813-4a7c-963f-7cf3040f4c82)
* ![image](https://github.com/user-attachments/assets/f73e0583-2afd-42ba-9f9a-b8f305eab37e)
* ![image](https://github.com/user-attachments/assets/11c97047-cda6-4cf1-a146-37417f89c2e8)
* ![image](https://github.com/user-attachments/assets/af4d6993-e6dc-485e-8695-d48b42cb853f)
* ![image](https://github.com/user-attachments/assets/214be11b-e063-4894-afbd-aad907fa3421)
### Using Third-party Form Libraries
* ![image](https://github.com/user-attachments/assets/cfd636a6-3354-4f14-a5e5-c05c346f3f42)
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
