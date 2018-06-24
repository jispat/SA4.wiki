### Project Setup

This is the sample application using the C#.Net, Web API, MS SQL, Angular 4. for local project execution, you should do following steps.

MS SQL:

1) Open project in Visual Studio
2) Right click on Muktas.ERP.DB, Select Publish
3) Provide your database connection information and Click on Publish

Web API:

1) Open project in Visual Studio
2) Rebuild Muktas.ERP.API
3) Right click on Muktas.ERP.API, Select Properties, Goto Web Section, Just click on "Create Virtual Directory" button
4) Open web.config file, Update Connection string info and update SMTP info.

Angular 4:

1) Open Visual Code
2) Open Muktas.ERP.Web Folder
3) Open Terminal
4) Execute nmp install command
5) Execute ng serve command
6) Open http://localhost:4200/ url in chrome browser
