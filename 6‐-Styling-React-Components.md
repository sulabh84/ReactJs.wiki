### Overview
* ![image](https://github.com/user-attachments/assets/45996019-cf1d-467d-958d-638ec158d71d)
### Styling React App with Vanilla CSS
* ![image](https://github.com/user-attachments/assets/05d2fb3b-abfc-478a-a976-9e5ef89150fa)
### Vanilla CSS Styles are not scoped to Components
* here we feel that header.css is only applied to header.jsx only because it import it but it is not and other component will also impacted even if they dont import that css file
* ![image](https://github.com/user-attachments/assets/58d1affc-5c2c-43b4-b190-2d08afee13bf)
### Styling React Apps with Inline Styles
* ![image](https://github.com/user-attachments/assets/072e7461-5bd3-40e2-899b-91f3d3c52660)
* ![image](https://github.com/user-attachments/assets/84e0ec99-f780-47d3-81ad-3c5e0dd2b0c3)
### dynamic and conditional inline style
* ![image](https://github.com/user-attachments/assets/9f385da7-c455-4727-8204-3fc8f834a58e)
### dynamic and conditional conditional styling with CSS files and CSS classes
* ![image](https://github.com/user-attachments/assets/e6864186-0d8d-4b5b-ac80-34722a052c51)
* below example where you want one class as default but another class as conditional
* ![image](https://github.com/user-attachments/assets/16f6b70e-91dc-4329-bc36-b3db6e0d0852)
* solution
* ![image](https://github.com/user-attachments/assets/ae1f7818-ee8b-4d38-a192-5e60c86340df)
### scoping CSS Rules with CSS Modules
* ![image](https://github.com/user-attachments/assets/c53caa3c-af3d-490e-b013-293ccacacde0)
* for that we need to use fileName.module.css 
* ![image](https://github.com/user-attachments/assets/9f9125f7-30e6-485b-930f-2e59a22906cb)
* build process will create a object which we need import differently in components
* ![image](https://github.com/user-attachments/assets/72e122a0-6df7-4eac-aa65-e2e1796b674f)
* here build process will generate the css classes with random name which is available only for that component which disallow other component to use it
* ![image](https://github.com/user-attachments/assets/c46859bd-02c1-47b2-9af1-cfc19f23bf89)
### Introducing "Styled Components" (Third-party package)
* these are special components, which we need install separately 
* ![image](https://github.com/user-attachments/assets/2f7d0a38-c076-4b09-963f-5fef094263fa)
* restart the app 'npm run dev' command
* now to use it we need to import the component
* ![image](https://github.com/user-attachments/assets/9e9d2679-3544-4dcd-8bbc-b6cee776d900)
* this component has lots of properties which mapped to html elements
* ![image](https://github.com/user-attachments/assets/7c00b0c0-8b28-4590-9cb0-35babd3c0363)
* it uses an approach called tagged templates, which is a java script feature
* ![image](https://github.com/user-attachments/assets/f21733bc-d375-462e-b223-aeeec75c0056)
* ![image](https://github.com/user-attachments/assets/bf8e96e0-4dc4-458a-a504-88093f5f44b6)
* replace div with this new component
* ![image](https://github.com/user-attachments/assets/57c0572e-f802-4701-9cbd-5e8804d6c3b9)
### Creating Flexible component with Styled components
* these component not only use the custom properties but also pass these properties to underlying html element
* Below is the example where it will not only add custom css but also add className as well
* ![image](https://github.com/user-attachments/assets/1939eb6f-d2e6-45ab-af2e-cc60151775c1)
* ![image](https://github.com/user-attachments/assets/c5b545f0-74af-4dc7-bd8b-54d80a6ee199)
### dynamic and conditional styling with Styled components
* we can set value dynamically in styled components
* ![image](https://github.com/user-attachments/assets/3884144d-2ce7-4faa-be55-015d3ceb0945)
* ![image](https://github.com/user-attachments/assets/b23737d5-c477-4847-93e4-fc1273eabfb1)
* ![image](https://github.com/user-attachments/assets/c607d32b-8871-4f29-a757-f572bc77e50e)
* we can use '$' sign before our property name so that it will not have inverse effect when custom property is passed to html element
* ![image](https://github.com/user-attachments/assets/6e96e7fc-94a7-452d-8d3d-41614786a2de)
* ![image](https://github.com/user-attachments/assets/9677cb88-8414-4b08-9c15-28a4c9cdb715)
### styles components: Pseudo Selectors like hover, Nested Rules & Media Queries
* all subclasses can be written inside the styled component with '&' keyword
* ![image](https://github.com/user-attachments/assets/c61b9fec-198e-44a8-b499-ec25ebf06189)
* ![image](https://github.com/user-attachments/assets/23bb532b-4828-40b6-9a8a-52c06ae24b4f)
* ![image](https://github.com/user-attachments/assets/09c55be7-6aea-4b84-9002-62e61973d690)
* ![image](https://github.com/user-attachments/assets/14c73d59-25ac-4ea7-bfa6-d9eb8b746e58)
* ![image](https://github.com/user-attachments/assets/ecbe9566-666b-426a-b05c-ef43ff1b48e7)
* ![image](https://github.com/user-attachments/assets/db2a08d6-7ea8-4964-9362-66494cde7df4)
### introducing Tailwind CSS for React App Styling
* it is tiny utility classes which needs to be added to the component
* ![image](https://github.com/user-attachments/assets/87df3d6d-0c72-4603-ad23-11a31b70988a)
* to install it, we need to go to the Tailwind website and install section, search for vite installation
* ![image](https://github.com/user-attachments/assets/f81dd648-ea9d-42ae-aed7-8216bda317d3)
* we can also install tailwind plugin to visual studio code, it will give tailwind className suggestions
* ![image](https://github.com/user-attachments/assets/f9a42762-99d5-4088-a361-b2f6fac1d952)
* read documentation for more information about classes
* ![image](https://github.com/user-attachments/assets/f7e5218c-df30-4e91-9707-fcea927db9af)
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf
* sdfsdf


