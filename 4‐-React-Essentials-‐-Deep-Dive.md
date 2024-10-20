### Introduction
* ![image](https://github.com/user-attachments/assets/ffacfcb1-8210-4475-9142-461420c5b42b)
* ![image](https://github.com/user-attachments/assets/6dac0677-6da7-46d5-b572-49d31976c5fa)
* ![image](https://github.com/user-attachments/assets/53a44856-5b93-435e-bde1-9f3310726552)
### Working with Fragments
* From component we need to pass one value but below will return two like Header and Main so it will not work
* ![image](https://github.com/user-attachments/assets/b71843d3-b890-4f37-88c4-525480361e7a)
* Below will work with div element
* ![image](https://github.com/user-attachments/assets/866d9caf-fdce-4bf7-b31d-ce55d37b26bd)
* But this "div" tag is unnecessary because it is just used to wrap the other tags
* we can use Fragment from react
* ![image](https://github.com/user-attachments/assets/4628d981-6ae9-4525-a236-f87d059021df)
* ![image](https://github.com/user-attachments/assets/714ce32c-f7dd-4b69-a246-3959332ffae5)
* Even in new projects Fragment is also not needed but we can use empty tags
* ![image](https://github.com/user-attachments/assets/a5c1a3c9-43f3-43d8-9419-d003a4ef019a)
### When to split Components
* if you have many responsibilities in one component than its better to divide into multiple components
### Problem: Props are not forwarded to Inner Elements
* "id" property will not be forwarded as custom property
* ![image](https://github.com/user-attachments/assets/64d342f7-2231-4645-9a97-741214da26a6)
* ![image](https://github.com/user-attachments/assets/d638b7f5-cbf5-4617-a4ee-2ddc5b45aa2f)
* ![image](https://github.com/user-attachments/assets/39ce6bee-58ec-41f9-8165-2fb6810a4175)
* Solution is to add id in the component as well
* ![image](https://github.com/user-attachments/assets/a6f58466-49e4-4261-b90d-4b572df95b02)
* "forwarded props" or "proxy props" to have automatically forwarded props
### Forwarding props to wrapped element
* ![image](https://github.com/user-attachments/assets/9b62bc29-7b93-453f-8c6b-064839b72954)
* Below will send extra props directly 
* ![image](https://github.com/user-attachments/assets/a2396a92-db07-4e25-804d-eb58106e9241)
### Working with Multiple JSX slots
* ![image](https://github.com/user-attachments/assets/b35205b4-c149-46ee-9c8d-a6473af7bc11)
* we can pass html code to the button attribute
* ![image](https://github.com/user-attachments/assets/a1c84561-d473-4753-bbca-fd5ba84bb7b5)
* ![image](https://github.com/user-attachments/assets/0a8cd09c-2975-4af8-b76b-028b430d7cb4)
### Setting Component types dynamically
* Passing Tag as a argument to a Component
* ![image](https://github.com/user-attachments/assets/52762d16-9052-4404-acc8-b7dfb758ec5b)
* ![image](https://github.com/user-attachments/assets/63cf6802-d6e6-4a75-b26b-c78d8ba2bf6e)
* we can also pass custom tags as well
* ![image](https://github.com/user-attachments/assets/936c72f1-ca97-42e7-9e09-2e6610339192)
* or we can use short hand as well
* ![image](https://github.com/user-attachments/assets/2032068b-c2a6-4a45-bb2e-282b82f767af)
### Setting Default Prop values
* we can use default value in the prop argument
* ![image](https://github.com/user-attachments/assets/2f4026a2-7f0c-4169-a5cb-8fd83a5aef71)
### Not all content must go into Components (Tic-Tac-Toe Game)
* we can add static content in index.html
* ![image](https://github.com/user-attachments/assets/1ebcab61-ecc2-4d8d-b52b-3c8952f4090f)
* ![image](https://github.com/user-attachments/assets/fa761e4a-3348-4b70-8244-d0fb30d6ad60)
* ![image](https://github.com/user-attachments/assets/60ab2ad6-e28a-4b1b-a543-913465ab0fb5)
* ![image](https://github.com/user-attachments/assets/3dd34ed1-0a03-48ba-a94b-dad3fb164a1c)
* ![image](https://github.com/user-attachments/assets/ce4a572c-e916-413c-8bc5-56ae431c292c)
### New Project: first steps Towards out Tic-Tac-Toe Game
* ![image](https://github.com/user-attachments/assets/880ecf97-fde1-439b-b39f-91b42fc55fbc)
* ![image](https://github.com/user-attachments/assets/c3fc792a-8f6d-4049-83f5-3bfeeac0c388)
* ![image](https://github.com/user-attachments/assets/acfe61a4-ce00-4965-a1f0-42d979d0bd11)
* text box usage
* ![image](https://github.com/user-attachments/assets/43a77d99-d7a7-42d9-8e1a-c5e4b4b62411)
* ![image](https://github.com/user-attachments/assets/2305ac3d-64da-40e1-8e15-4e79479b1e5d)
* ![image](https://github.com/user-attachments/assets/80519f4b-aa02-4a5b-a522-d120c8cde177)
* how to update the value from the text field and it is also called "two way binding"
* ![image](https://github.com/user-attachments/assets/27258580-7b2c-45af-bd8d-1e1bc8929519)
* Create a Gameboard
* ![image](https://github.com/user-attachments/assets/f1242fcd-a444-431a-9c61-c25064f332e1)
* ![image](https://github.com/user-attachments/assets/09e75a42-0630-43e6-bed9-7af4aad24a69)
* ![image](https://github.com/user-attachments/assets/62bd1f8f-2805-47ba-a443-d98df5803d5a)
### Best Practice: updating object state immutably
* ![image](https://github.com/user-attachments/assets/45911a55-2bf9-4856-a6b6-3eb81214b6fb)
* In below value of the Array will be updated even before the function call so we need to make copy and then update
* ![image](https://github.com/user-attachments/assets/e78c289e-4f1d-44cc-802e-fdfcf675312e)
* Below is the solution to update the state in immutable way
* ![image](https://github.com/user-attachments/assets/e837af75-cb5d-40be-912a-0787bc08a23d)
* ![image](https://github.com/user-attachments/assets/e2221399-90cb-43cf-a42d-f74dfe52c752)
### Lifting the state up
* ![image](https://github.com/user-attachments/assets/1ba19e67-8a30-4b23-84cb-d2e57ce043c9)
* ![image](https://github.com/user-attachments/assets/54c97670-e652-4552-9e54-ecedeece5500)
* ![image](https://github.com/user-attachments/assets/5880b5ce-95cf-4e77-9caf-417171e2905b)
* ![image](https://github.com/user-attachments/assets/37f88484-1c06-4429-aca0-cdfec1b3ad42)
* ![image](https://github.com/user-attachments/assets/0976f106-59c5-4549-abf2-ead340fc6ff4)
* ![image](https://github.com/user-attachments/assets/ad7c38b4-30f7-4442-addc-adc2adce0081)
### Avoid intersecting states
* Lets add the logs when user is clicking on the button
* ![image](https://github.com/user-attachments/assets/6d2db9a6-937f-418e-b164-8ad0390146d5)
* ![image](https://github.com/user-attachments/assets/5b33500d-77f3-4b81-8019-2b8aa66d0782)
* doing the above is not good because same data is saved in Gameboard component
### Prefer computed values & avoid unnecessary state management
* ![image](https://github.com/user-attachments/assets/8a8ffbf7-5544-40c5-9dd9-3726840e84a2)
* ![image](https://github.com/user-attachments/assets/234e47f8-0950-47e5-8dbf-cfc98dddf24e)
* ![image](https://github.com/user-attachments/assets/c4bce9e3-7afc-4da5-adeb-734fa2d6971d)
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdf
* sdfsdfs
* sdfsdfs
* sdfsdfs
* sdfsdfs
