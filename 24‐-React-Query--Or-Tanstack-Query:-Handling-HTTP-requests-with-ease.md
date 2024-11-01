### Overview
* ![image](https://github.com/user-attachments/assets/2447a5c1-66cb-4d0e-b8ab-1cbe05b0596b)
* ![image](https://github.com/user-attachments/assets/b34633d8-298f-4b21-aec1-a20716f6efe3)
* ![image](https://github.com/user-attachments/assets/324cb9d9-8114-4106-a385-b5a4390f683b)
* best way to learn is the official documentation
* ![image](https://github.com/user-attachments/assets/e74e7a90-f947-4b65-a8a2-e660e2a807d3)
* ![image](https://github.com/user-attachments/assets/17462645-71b4-41d0-9425-be465bbe596b)
### Tanstack Query (React Query): what & why?
* ![image](https://github.com/user-attachments/assets/591b9b83-c3ff-423b-b2c9-7a244dc8adca)
* ![image](https://github.com/user-attachments/assets/d9b9d2f4-c1e8-4c26-87e9-37e8f5208cdb)
### Installing and using Tanstack Query - and seeing why its great?
* ![image](https://github.com/user-attachments/assets/7988ca81-53a4-4877-8c8f-b872f840e3ec)
* check for tanstack version 5 installed, if beta version is not installed in above command
* ![image](https://github.com/user-attachments/assets/a9a97651-1ba4-41ca-ac79-0011231e9940)
* install dependency in the project
* ![image](https://github.com/user-attachments/assets/2917fb54-ab66-4d04-8697-1a0551703b55)
* ![image](https://github.com/user-attachments/assets/4d4950a7-dc73-4329-b07b-fbdad086d527)
* need to use "useQuery" hook
* ![image](https://github.com/user-attachments/assets/228a9a4d-d023-40f4-af73-135d310f118b)
* ![image](https://github.com/user-attachments/assets/d1b9b0e5-ed2b-4af9-85f5-7ff4f30b4d89)
* queryFn: define the actual function to be called with will call the actual http url and this function should return a Promise
* queryKey: this is used by the Tanstack query to cache the data for a particular request
* ![image](https://github.com/user-attachments/assets/6f0ba040-08ae-47be-a81d-0402d00c8b69)
* returns and object and key like "data" is used to fetch the data, "isPending" to check if response available, "isError" which is set if any error happen during the http method call, "error" which has the actual error which occur
* ![image](https://github.com/user-attachments/assets/c088b4e9-4a64-465f-8c63-a62eba2da8a1)
* ![image](https://github.com/user-attachments/assets/0069bb45-373d-4831-9bce-aab36d2019e8)
* ![image](https://github.com/user-attachments/assets/9f4959a9-8005-4439-8412-54e37e2e1730)
* Problem: if we run the above code then we will get below error
* ![image](https://github.com/user-attachments/assets/944196de-3346-4c6e-8a19-a8dd7fc74b83)
* Solution: we need to wrap the parent component with QueryClientProvider
* ![image](https://github.com/user-attachments/assets/c33abb50-aeec-414a-a477-153436299084)
* queryClient: has the configuration which is required by QueryClientProvider
* ![image](https://github.com/user-attachments/assets/ba4adb4f-8dc6-4378-b33e-c2f0da829bd9)
### Understanding & Configuring Query Behaviors - Cache & Stale Data
* useQuery first respond with data if key is present in the cached data then on background it fire a query to get check the latest data and then replace the UI with latest data
* staleTime: default value is 0. if we want to tell the useQuery to fetch the data on an interval for background query but use cache data immediately 
* gcTime: default is 5 minutes. it tells how long the data will kept in the cache
* ![image](https://github.com/user-attachments/assets/44964aed-fc68-4842-b2a8-fbfa7c8b6f38)
### Dynamic query functions & Query keys
* ![image](https://github.com/user-attachments/assets/6b9c209e-f0f6-41e3-802b-83c741b58701)
* ![image](https://github.com/user-attachments/assets/988c160f-6324-4d1b-8d05-5dbc797734d6)
* ![image](https://github.com/user-attachments/assets/e857271b-0da8-4ce6-aaa2-91346ba620d2)
* ![image](https://github.com/user-attachments/assets/85b49e44-9ffc-4fa5-9924-346b85e92f59)
### The Query Configuration Object & Aborting Requests
* in useQuery queryFn function is passed with some default values
* we see by printing the input to the console logs
* ![image](https://github.com/user-attachments/assets/2fec8949-b53d-483c-8979-fc788f3f93d6)
* This also pass a signal which can be used to abort the query
* ![image](https://github.com/user-attachments/assets/9f328011-d77e-42b3-815f-ac512ad2718c)
* we can use signal and pass it to the fetch query to abort the request
* ![image](https://github.com/user-attachments/assets/9cab43ad-25cc-4c06-8894-70edd5dbe009)
* second parameter searchTerm which passing it to fetchEvents it needs to be an object and the same key in the object to be extracted on the method definition
* ![image](https://github.com/user-attachments/assets/4f03f9cd-5034-4f72-aba2-2cdb1c18fec5)
* also need to pass the signal
* ![image](https://github.com/user-attachments/assets/3b271e73-3b1e-4d06-a6e8-cf1bf2890633)
* ![image](https://github.com/user-attachments/assets/fba01d38-5a6d-4604-b3aa-953259347ad5)
### Enabled & Disabled Queries
* Problem: On first time loading the page, we have not entered any key so all the result is queried without any searchTerm which is fine but we dont want to query or show the data without entering the searchTerm manually
* Solution: we need to disable the search term query until search term is not entered manually 
* ![image](https://github.com/user-attachments/assets/8af8a90b-e9f0-4f2d-8edc-beb2737b9fb5)
* Problem: above solution will not work, if user enter some key then clear, it will still show last result. And if user clear later after entering some value then we might have to query all the data
* Solution: first useState should not have any default value, then check if searchTerm for useState is undefined
* ![image](https://github.com/user-attachments/assets/683ceede-7da3-46d4-ad3a-28a1c6a3b189)
* ![image](https://github.com/user-attachments/assets/391f05e9-ba13-4d1c-9c40-6661440d1e99)
* Above works fine
* Problem: we see an spinning animation while we dont enter any value in searchTerm textbox
* ![image](https://github.com/user-attachments/assets/c01a3924-cb4e-405d-997a-79d62d354791)
* Cause: it happen because isPending is always true if nothing is passed to searchTerm
* ![image](https://github.com/user-attachments/assets/8bee62d4-8b85-4a06-ac52-ef1825741874)
* Solution: we can use isLoading instead of isPending
* ![image](https://github.com/user-attachments/assets/bd1da7ad-e05e-4214-b484-f8896297ffee)
* ![image](https://github.com/user-attachments/assets/9bf040ff-1429-4224-8d34-c5e80447856f)
### Changing Data with Mutations
* we want to use http post request using React Query
* useMutation is not used for cache the data because we are sending the data to be updating on the backend 
* ![image](https://github.com/user-attachments/assets/626fdf90-4420-4cdc-8514-c01c3e35c79d)
* ![image](https://github.com/user-attachments/assets/24fada9d-23a3-4329-8af6-668c4a73b9e3)
* mutate function in the response is important, it tells when to call the useMutate function actually
* ![image](https://github.com/user-attachments/assets/77ddd25a-8e70-42f7-a01f-c9bc3ed2811e)
* Problem: if there is an error then above code is not handling it and UI shows nothing until we debug from console logs
* ![image](https://github.com/user-attachments/assets/23e3d1fd-7f58-48db-a47a-ff9d94cc9a4d)
* ![image](https://github.com/user-attachments/assets/f37bb0d4-1826-4c82-9249-13be20728da5)
* ![image](https://github.com/user-attachments/assets/d366f268-0bc3-498d-a9b3-f39c76f640a6)
* ![image](https://github.com/user-attachments/assets/d5d4bab7-467a-4a9b-b570-da44d06a958d)
### Fetching more data & Testing the mutation
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
