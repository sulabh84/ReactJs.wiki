### Overview
* ![image](https://github.com/user-attachments/assets/3f501cb5-61cf-4f14-95a2-263ccc8e7bb0)
* ![image](https://github.com/user-attachments/assets/4982ae02-e362-459e-b87f-4e77205325a4)
### Routing: Multiple pages in Single page application
* ![image](https://github.com/user-attachments/assets/d16fd595-1022-4ab6-9f6c-ac35a25eda02)
* ![image](https://github.com/user-attachments/assets/e2b47626-00cd-4f18-bc1e-bc7daab16a8f)
* ![image](https://github.com/user-attachments/assets/33c672e6-a3b1-4109-b091-7255babdf6ca)
### Project setup & installing React Router
* ![image](https://github.com/user-attachments/assets/37cf7f8f-2cbb-462a-bc0a-95a0c0bace40)
* ![image](https://github.com/user-attachments/assets/d3bfef5a-a30c-46d6-999c-5aee44b381bc)
### Defining Routes
* import createBrowserRouter 
* ![image](https://github.com/user-attachments/assets/1e8d2cc6-73ab-4546-b437-bafb88a07882)
* ![image](https://github.com/user-attachments/assets/e4905753-c0bd-45b6-b60d-b1125d6eca07)
* ![image](https://github.com/user-attachments/assets/5f27abba-8fbf-4515-bb25-b893eafd1c02)
* ![image](https://github.com/user-attachments/assets/bcc6da7d-7482-44ca-81b1-11a4053734a1)
* ![image](https://github.com/user-attachments/assets/c7745c95-9fa8-459a-bfa7-16724c301873)
### Adding a second Route
* ![image](https://github.com/user-attachments/assets/b398ed6d-136c-4410-a34a-97badd484ec2)
* ![image](https://github.com/user-attachments/assets/0328e691-49e2-455c-8033-35ff0d42c5f1)
* ![image](https://github.com/user-attachments/assets/50cbb7dc-3074-4ee7-9c76-640e3cfb6da1)
### Exploring an alternative way of defining routes (Older Way - JSX way approach)
* ![image](https://github.com/user-attachments/assets/187266b1-ed04-4ab8-86d9-f0ef578a3986)
* ![image](https://github.com/user-attachments/assets/f891486a-f0b6-45a9-93d6-5f9987260484)
### Navigate between pages with Links
* ![image](https://github.com/user-attachments/assets/e7976ced-8244-4849-ba96-fa6e76b03f26)
* ![image](https://github.com/user-attachments/assets/2202548b-1891-4e00-a1f6-3761bfb4cbd6)
* Problem: This will load the entire react again, all java script again, and it will be very slow and heavy work, we will loose all the benefit of single page application
* Solution: Let the react router know to redirect and let it take care not loading the entire website
* ![image](https://github.com/user-attachments/assets/a7d60df9-4bd2-416f-a37f-4d1274ce588a)
### Layouts and nested routes
* ![image](https://github.com/user-attachments/assets/723b5169-9464-4359-b9f4-c82d7c5bcbf6)
* Problem: Adding the above is trouble because we need to add the above in all component/pages otherwise it will not be visible, and we can use outside of router tag in App otherwise Link navigation will not work
* Solution: little complex
* ![image](https://github.com/user-attachments/assets/c2dcb2b9-94cd-424f-b536-db7408042fe7)
* ![image](https://github.com/user-attachments/assets/0cf4cd52-2311-471b-8742-bbd2ae06e9a2)
* move all other routes to the root element
* ![image](https://github.com/user-attachments/assets/e9cbea1c-471c-4933-98e9-7b972d37fcfc)
* "Outlet" where the child component will render to
* ![image](https://github.com/user-attachments/assets/0fa57659-a571-4cfe-a5d0-b30474ecaa84)
* ![image](https://github.com/user-attachments/assets/424893b3-6da9-47a9-aea9-417304976ae0)
### Showing Error Pages with errorElement
* be default wrong url shows the below error page
* ![image](https://github.com/user-attachments/assets/51e1008f-6309-4dd3-b03c-44695a71d080)
* ![image](https://github.com/user-attachments/assets/0bf6364b-99b9-404b-9d53-fb7e6daedacb)
* ![image](https://github.com/user-attachments/assets/7fdabc6c-15c0-440c-bcc1-dd3bd92e023e)
### Working with Navigation Links (NavLink)
* how to show which link is active from the menu, solution is NavLink
* ![image](https://github.com/user-attachments/assets/9b27b18c-b0a6-44e5-824d-1d0b09293139)
* ![image](https://github.com/user-attachments/assets/5da983fa-df2a-4d35-bcd4-a42406581bfe)
* Problem: isActive will also be active for root path, so it will not correctly show the hightlight
* "end" property in the NavLink only be added to the path which has child path otherwise not needed
* ![image](https://github.com/user-attachments/assets/c4810423-7d68-44af-ba18-5030c7286730)
### Navigating Programmatically 
* we will not use normally and we need to use Link tag only
* we need to use useNavigate hook to programmatically navigate
* ![image](https://github.com/user-attachments/assets/b40a1347-2e69-4831-a8af-5901bc676847)
### Defining & Using Dynamic Routes
* Problem: if we want to show different product details based on product id dynamically
* ![image](https://github.com/user-attachments/assets/5a8eea09-af65-4301-b0ba-00b50aee37e4)
* Solution: we need define path params
* ![image](https://github.com/user-attachments/assets/e02fb248-bac0-4da4-a275-bbe4d92e0377)
* ![image](https://github.com/user-attachments/assets/cac065b2-fa13-4e6a-b74a-0cdcbbecd217)
### Adding Links for Dynamic Routes
* ![image](https://github.com/user-attachments/assets/b4cc44e9-d406-4a91-95d2-0e6f3c7b46ca)
* ![image](https://github.com/user-attachments/assets/61a0767c-c2d1-44f0-bc89-c44e7601de2e)
### Understanding Relative and Absolute Paths
* Problem: below child paths will not work because those start with "/" which is absolute path
* ![image](https://github.com/user-attachments/assets/67c75837-f1b1-420b-8e07-fd8e94939955)
* Solution: make it relative path by removing "/" from child paths, it means child paths will added after the root path
* ![image](https://github.com/user-attachments/assets/b45e8c88-3018-43ce-9264-730ffe158804)
* ![image](https://github.com/user-attachments/assets/8a5ad4fa-c97c-4818-9f7e-1c456f01ece8)
* ![image](https://github.com/user-attachments/assets/d4b26797-8b86-4205-929e-69e2e4301dc5)
* ![image](https://github.com/user-attachments/assets/c547aa3a-d938-48ec-ba7f-c4792bec022f)
* Problem: it will go to the /product/productid to /root not to /product because it is relative to root to go back
* Solution: use relative property, default value is 'route' but we can change it to path
* ![image](https://github.com/user-attachments/assets/22d5fc17-c506-498f-ad9e-281da84e4720)
* ![image](https://github.com/user-attachments/assets/68f4f936-d934-4bbc-ab7c-d99ecb8f97a8)
### Working with Index Routes
* Special property we can add to some routes like HomePage route below
* ![image](https://github.com/user-attachments/assets/8f191129-fa4a-4149-b4bc-84439e8c8f62)
* below is called index route and it will be active if root path is active
* ![image](https://github.com/user-attachments/assets/3df0a262-90b6-4a70-877d-2bdd3f6a129a)
## Time to Practice: Problem
* Given a problem which needs to be solved with all above concepts 
## More Advanced Features of React Router
### Data Fetching with a loader()
* Problem: event page will first load and then trigger the http request to get the images and render, but if we want to fetch the image first then render the page
* Solution: React Router actually allow us to do, if we are using react-router version 6+
* "loader" function will be called before calling the api
* ![image](https://github.com/user-attachments/assets/07c8066d-83c1-496b-9d86-c5a5764b476b)
* ![image](https://github.com/user-attachments/assets/7a9fb5b0-b9cc-45d5-97b6-bfacf7a65d91)
### Using Data from a Loader in the Route Component
* ![image](https://github.com/user-attachments/assets/529efe5c-5a45-4347-8dc3-b46d029c1c11)
### More loader() data usage
* ![image](https://github.com/user-attachments/assets/5233ef42-4bb4-45b1-a78f-66bdab2431a6)
### Where should loader() code be stored?
* ![image](https://github.com/user-attachments/assets/4d4065d4-0dd3-4039-8c66-76e24b69d93b)
* ![image](https://github.com/user-attachments/assets/4e306052-ab0b-460e-af92-16e80233eb53)
* ![image](https://github.com/user-attachments/assets/4485a712-e1de-45ac-a1c9-89eb61895286)
### when are loader() functions Executed?
* React route first call the loader ultimately Api then load the component 
### Reflecting the current navigation state in UI
* "useNavigation" hook can be used to identify if we are middle of fetching the data
* ![image](https://github.com/user-attachments/assets/281aa906-7f3b-4fb6-9c14-8adc7e18aed8)
* ![image](https://github.com/user-attachments/assets/e7d23102-d154-4896-9b82-81482238730b)
* ![image](https://github.com/user-attachments/assets/a3fe7165-1ca7-49af-ba9a-37938c839561)
### Returning Responses in loader()s
* "fetch" function actually return a Promise<Response> object
* so we can directly return the Response object rather extracting the data from it
* ![image](https://github.com/user-attachments/assets/28ecca8c-4433-468e-b7d1-7802b2363c0a)
* ![image](https://github.com/user-attachments/assets/e62988f4-dfb5-4416-9ba6-c9c9e5db237c)
### Which kind of codes goes into loader()s
* "loader" function are not React Component so we cant use react functions like "useState" but we can use any browser function like cookies etc.
### Error Handling with Custom Errors
* we can return a custom Response object in case of error
* ![image](https://github.com/user-attachments/assets/5f1fd350-0c15-46fd-a9a9-133341cb1b36)
* ![image](https://github.com/user-attachments/assets/3f842106-ef66-47b2-80ef-453b405c8b84)
* Alternative to the above solution, we can throw an error
* ![image](https://github.com/user-attachments/assets/6f0c431d-14ce-42a1-930c-fa6033b11f4d)
* Note: if error is thrown then router will pass this error to the nearest errorElement in the router configuration
* ![image](https://github.com/user-attachments/assets/27d2cdcc-2b8e-40f3-9fa6-f50064a61673)
* ![image](https://github.com/user-attachments/assets/915b4139-ae48-49dc-8d7f-55a39fd0a7a7)
### Extracting Error Data & Throwing Responses
* to check which kind of error is thrown we can throw Response object 
* ![image](https://github.com/user-attachments/assets/7cd18d0a-5065-48b3-b76e-ada51c1f0266)
* we can use useRouteError hook to catch the thrown error object
* ![image](https://github.com/user-attachments/assets/e0af39f5-88c6-40f5-a696-41d4d1af7fb1)
* ![image](https://github.com/user-attachments/assets/89b48855-8c15-487c-9fd4-54c053dfb07e)
### The json() Utility Function
* Rather creating the Response object and throwing it, we can use a utility function called "json()" which can be used to form a Response object
* ![image](https://github.com/user-attachments/assets/47e19c27-956a-480b-9d8e-93496ac24230)
* ![image](https://github.com/user-attachments/assets/1a78056e-3771-4382-8a5e-2a48f136e02d)
* we also do not need parse it again while using it
* ![image](https://github.com/user-attachments/assets/3c97ae75-125b-494a-8aa0-ab1e7c71584c)
### Dynamic Routes and loader()s
* Problem: how to pass parameter to the loader function, like load image based on eventid, like below how to get eventid as param
* ![image](https://github.com/user-attachments/assets/505615de-8ef6-4a21-8dd4-5a66630fc96a)
* Solution: loader function can have two params request and params
* ![image](https://github.com/user-attachments/assets/4f3789f4-433a-4aa1-a985-f8481678075a)
* ![image](https://github.com/user-attachments/assets/9f65ff70-5cec-4cef-84fa-cdc78534efa0)
* ![image](https://github.com/user-attachments/assets/8de7b3e6-5358-4b1a-b3c4-073e458401a3)
* ![image](https://github.com/user-attachments/assets/ea023a86-6e48-491b-a7ee-7d142ee748e3)
### The useRouteLoaderData() Hook & Accessing Data from other Routes
* Problem: if two component wants same data but call comes to first router lets say EventDetailPage then with edit button click, it goes to EditEventPage, so we want to show the same data on EditEventpage as EventDetailPage show
* Solution: we can move loader to parent route and make both the route as child routes
* ![image](https://github.com/user-attachments/assets/7a6d4708-5db3-461e-aab1-539bdf537938)
* Problem: Above will not work
* Solution: add id to the parent route, and use useRouteLoaderData hook
* ![image](https://github.com/user-attachments/assets/72f12b7e-857f-4084-b7ab-b05445003ab8)
* ![image](https://github.com/user-attachments/assets/47adfc4c-8dc4-4fad-9397-56259000de31)
* ![image](https://github.com/user-attachments/assets/7ba7a761-0cc0-439b-996e-50d0f204e75a)
* ![image](https://github.com/user-attachments/assets/cb7c2a8a-b9d9-460a-ad9d-d17667800074)
### Working with action() Functions
* Problem: we want send the data to backend http api on form submission using React Routes
* Solution: use action property in the routes
* Note: we need to have name property on every tag inside the Form tag to get the data in the action router call
* use "Form" component from react router dom, and add method property to the Form tag
* this data will be forwarded to the action function by React route
* ![image](https://github.com/user-attachments/assets/9f4e1534-09cf-4b4c-82ee-55a85ecb33f8)
* ![image](https://github.com/user-attachments/assets/27e43185-527d-4a4b-b2df-843b534c97c2)
* ![image](https://github.com/user-attachments/assets/b5de7308-0223-44da-8580-2b4f65c1a2cf)
* ![image](https://github.com/user-attachments/assets/d474c2c9-bf1a-4abd-836a-a7d04e3b71f7)
* Problem: on clicking on save, nothing happen. Actually api is called but we did not define what to do after successful backend call
* Solution: we need to use "redirect" function, and tell it to go which route
* ![image](https://github.com/user-attachments/assets/f79d3068-139f-4a1a-9019-a113745bba52)
* ![image](https://github.com/user-attachments/assets/2c82dee0-c5a2-452d-aa05-f3e4a3352476)
### Submitting Data programmatically 
* Problem: delete an event with confirmation window
* ![image](https://github.com/user-attachments/assets/c24ad66d-933f-4ad1-91ce-9a97d4341471)
* ![image](https://github.com/user-attachments/assets/3160cfc0-23a0-4b41-8d5d-e09f8c575cdc)
* ![image](https://github.com/user-attachments/assets/0e9704be-31d9-42aa-a44a-02e252fa36dc)
* Problem: we cannot use Form here because we want to show confirmation window and if user say ok then only we need to submit a form
* Solution: we need to submit the Form programmatically using "useSubmit" hook
* submit has two argument, first: data, second: object with method and action to redirect the page
* ![image](https://github.com/user-attachments/assets/c3265c09-8f1d-4786-9e28-cb13df614f3f)
* ![image](https://github.com/user-attachments/assets/9a3a600e-c32a-49de-8a46-56000da9498c)
### Updating the UI state based on the Submission status
* Problem: lets say if submitting a new form is taking time because backend api is very slow, so we want to show user a message and we need to disable the submit button so that user should not click on it again
* Solution: use "useNavigation" hook
* ![image](https://github.com/user-attachments/assets/d4109242-28e1-49f8-86da-c2274aa3c314)
* ![image](https://github.com/user-attachments/assets/99b7213f-6302-4c3a-a017-29c04a2b0641)
* ![image](https://github.com/user-attachments/assets/6bbadb4d-9cbe-4087-8910-a80e4bd44b90)
### Validating user input & outputting validation errors
* Problem: we can to show if any validation error happen on backend while submitting the form
* Note: we know the backend will send http code 422 if there is any validation error on backend
* ![image](https://github.com/user-attachments/assets/852dd01d-6c3e-4f3f-aa83-912c7b365c11)
* ![image](https://github.com/user-attachments/assets/a896a51a-67bc-4040-a0c0-73d75add82aa)
* Now we can use the data returned by the action function, we need to use "useActionData" hook for the same
* ![image](https://github.com/user-attachments/assets/d25154ed-ee27-4d41-a761-dcf5cbbfed23)
* ![image](https://github.com/user-attachments/assets/5b1b52d1-051e-4825-b4d9-014ac7cc57a4)
* ![image](https://github.com/user-attachments/assets/29dc5453-38f2-4583-bb84-98d0e5599255)
* ![image](https://github.com/user-attachments/assets/1caba28a-29f0-4ec6-a532-fac4e09d3940)
### Reusing actions via Request methods
* Problem: Edit form button is not working because we have not added any action to it
* ![image](https://github.com/user-attachments/assets/2062caa3-b657-4d14-99a0-afded266028d)
* We want to use the same action which we have used to submit a new form because code is almost same
* now use the method dynamically in the Form tag so that we can use it for patch/delete method call
* ![image](https://github.com/user-attachments/assets/c0f23a0d-ea82-4893-ab6d-6e63024f69bd)
* ![image](https://github.com/user-attachments/assets/2bfb89b2-09b3-459a-8074-f4e9e416b2d5)
* ![image](https://github.com/user-attachments/assets/87473407-9a5d-4fd6-9d0f-57905078fa20)
* ![image](https://github.com/user-attachments/assets/1f1f21f6-f209-4f9c-bdfb-c30eb82042e2)
* now we can access the method in the action function to make it dynamic
* ![image](https://github.com/user-attachments/assets/eeb221fe-69c8-4db5-a894-ee80844f38b5)
* ![image](https://github.com/user-attachments/assets/501ef63e-b697-410f-a99a-b43a78a2c1ab)
* ![image](https://github.com/user-attachments/assets/4aaa8654-ba41-4743-9488-7ac6fef62f5a)
* ![image](https://github.com/user-attachments/assets/0fcfc6b1-b5de-4321-b3a7-711f0591df37)
* ![image](https://github.com/user-attachments/assets/214a016b-655b-4a8b-ba9f-d9c3b2bb2f46)
### Behind-the-scenes work with useFetcher()
* Problem: News Letter subscription form is available on all the pages so we cant use React Form tag
* ![image](https://github.com/user-attachments/assets/5f46cd97-87ba-4e0d-9eda-e0050e232309)
* Solution: use "useFetcher" hook 
* ![image](https://github.com/user-attachments/assets/0549866a-adc6-4dcc-ad58-48e737a40a9b)
* ![image](https://github.com/user-attachments/assets/c2041a34-667f-4b86-8524-7d12fe7f1ce5)
* Note: with fetcher Form we dont move to the different page even after submission, it is like submit the action behind the scene and do not want to bring any route changes
* ![image](https://github.com/user-attachments/assets/a5eba3be-adaf-4595-9a29-e94a2be71853)
* Problem: How do we know if action is successful or failed or fetch the data after action
* Solution: fetcher object has data and state which we can use
* ![image](https://github.com/user-attachments/assets/6d6b9a68-55e9-4885-aa97-9970c7cd4ab3)
### Deferring data fetching with defer()
* Problem: if we use loader function in react routing then the problem is the page will load only after getting the data from loader function, so if we want to show other content until loader data comes then its a problem
* Solution: use defer() function, while calling the loader function
* defer() function require an object as an argument
* Note: loader function needs to return a promise (function needs to be async) otherwise there nothing to defer for defer() function
* ![image](https://github.com/user-attachments/assets/1d86f887-4318-496a-8db4-a92d7ecd6ade)
* ![image](https://github.com/user-attachments/assets/bc0628d0-0a5e-41e9-9468-92f0a8003fad)
* We need to use this loader function with defer, we need to use Await function
* ![image](https://github.com/user-attachments/assets/2b2d9cbc-e48c-4c9c-9219-e84f49fcf422)
* once resolve attribute is resolved then react router will call the body function
* Now we need to wrap the Await tag with Suspense Tag from react library
* Suspense is used for fallback until data comes
* ![image](https://github.com/user-attachments/assets/e8597c41-e71d-45a9-becd-1896a9700f4f)
* We will get an error because we need to return an event from loader function
* ![image](https://github.com/user-attachments/assets/83dca9bf-918a-47ac-ab65-ae75aadaa545)
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
