### Overview
* ![image](https://github.com/user-attachments/assets/e70a2266-9c64-40c5-a226-108b53b896d3)
* ![image](https://github.com/user-attachments/assets/078f7ea4-d8ff-4656-bf51-10cd4697e3a1)
* ![image](https://github.com/user-attachments/assets/22fd0f03-9cce-4744-99e4-cd0c17546e32)
* ![image](https://github.com/user-attachments/assets/19d34350-e557-4a13-9488-d42d0737fa24)
* ![image](https://github.com/user-attachments/assets/3486daab-1057-41f3-bd7f-e4e4be9f6619)
* ![image](https://github.com/user-attachments/assets/1d7a9900-8631-4c7e-a4a1-6cecff3cb1c9)
* ![image](https://github.com/user-attachments/assets/f29a1121-4d36-4c91-b23f-daef4d66fc8b)
* ![image](https://github.com/user-attachments/assets/3a5bdb41-55dc-4a38-a52f-4963c06f9ea9)
* ![image](https://github.com/user-attachments/assets/4759920d-ef0e-4a50-8bfb-e798cddff5fc)
### Preparing the App For Data Fetching
* fetch() function is provided by the browser to call http request
* it returns Promise object which can be used to fetch the response asynchronously 
* ![image](https://github.com/user-attachments/assets/9e6361c0-829d-4adf-a73f-f7ff2b1ac33e)
* ![image](https://github.com/user-attachments/assets/cbfea56a-ce8f-44e2-bbf3-c7eb3ff6741b)
* Note: above will cause a infinite loop because every load of the component api will be called and update the state again which will trigger the reevaluation again
* ![image](https://github.com/user-attachments/assets/d936924a-e6ef-44a9-8b9b-8b12c69b2cf5)
* ![image](https://github.com/user-attachments/assets/32a9434a-1100-4bf8-bf37-74fc5aef30b4)
* To access the image from the backend server
* ![image](https://github.com/user-attachments/assets/570507e5-ff7d-4b00-9df7-065d08715eda)
* Another way to write the below code, in more structured and readable 
* ![image](https://github.com/user-attachments/assets/b9645e27-0840-4e22-a605-1572fcb2eed7)
### Handling loading state
* to slow down the network call we can change the network calls to 3G
* ![image](https://github.com/user-attachments/assets/101a254c-515c-4735-bfcc-9204c6d8d58d)
* ![image](https://github.com/user-attachments/assets/e4d0aa59-ea01-4f5a-a87e-6260f5383078)
* ![image](https://github.com/user-attachments/assets/b0acbdc7-ccb3-43e1-9ce8-9a0e8c23d099)
### Handling HTTP errors
* ![image](https://github.com/user-attachments/assets/a3292629-0b07-4699-b8a1-9ddb29a89e44)
* ![image](https://github.com/user-attachments/assets/32334c54-ff1a-43c3-8dff-484a8ba95d46)
* ![image](https://github.com/user-attachments/assets/fd3fed38-67a4-4fdc-a37f-a61c281714a9)
* ![image](https://github.com/user-attachments/assets/7e1a6c17-c758-4e72-91ab-e16698c98b38)
* we can have error message or default if no error
* ![image](https://github.com/user-attachments/assets/3a0f7351-06b9-49e6-8cdb-b027bf059cc6)
### Extracting code & improving code structure
* move http call for places to a separate file
* ![image](https://github.com/user-attachments/assets/fd4a7395-bdc1-4164-8b2f-8a9a512233db)
* ![image](https://github.com/user-attachments/assets/23781b3a-4bd5-49df-8d56-3fdee30171d3)
### Sending Data with POST requests
* ![image](https://github.com/user-attachments/assets/c6ee8550-8f6a-4228-bb9c-db397d1a0632)
* ![image](https://github.com/user-attachments/assets/17c2d308-4785-4510-870b-e7c362682cec)
* ![image](https://github.com/user-attachments/assets/275224de-eb00-40d0-837d-41765dcf0958)
### Deleting data (via DELETE HTTP requests)
* use same POST Http call
* asfsd
* asfsd
* asfsd* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd
* asfsd