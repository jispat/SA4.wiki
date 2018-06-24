### Project Setup

This is the sample application using the C#.Net, Web API, MS SQL, Angular 4. for local project execution, you should do following steps.

MS SQL:

Open project in Visual Studio
Right click on Muktas.ERP.DB, Select Publish
Provide your database connection information and Click on Publish
Web API:

Open project in Visual Studio
Rebuild Muktas.ERP.API
Right click on Muktas.ERP.API, Select Properties, Goto Web Section, Just click on "Create Virtual Directory" button
Open web.config file, Update Connection string info and update SMTP info.
Angular 4:

Open Visual Code
Open Muktas.ERP.Web Folder
Open Terminal
Execute nmp install command
Execute ng serve command
Open http://localhost:4200/ url in chrome browser
