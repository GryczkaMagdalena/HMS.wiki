# Introduction

## 1. Introduction. 
Our goal is to create the Hotel Management System (HMS), which will improve hotel management on the administration level and help guests to contact with the service. Guests can use our system to summon cleaning service, or notify any room defects.
In big shortcut - we want to create application which will not only improve communication between guests and staff, but will also enable dynamic distribution of internal tasks, to assure their solution for reported problem in the fastest way.

## 2. Team.

### Magdalena Gryczka - team leader, backend developer. 
She coordinates work, and if everything's going well. Magda also cares about the quality of the product. She ensure that the product we're working on is at the top level.  She is also responsible for the specification of the project.

### Alan Leszczuk - frontend developer. 
He is responsible for the chosen technology stack for frontend. He is also responsible for the frontend's part of the documentation. Alan coordinates the infrastructure of the repository and takes care of the workflow of the branches.

### Maciej Łodygowski - backend developer. 
He is responsible for the part of works connected with the Visual Studio Online. Maciek provides a complete backend documentation and also is responsible for the chosen technology stack for backend. He provides Jenkins infrastructure for continous integrity system, due to make daily builds on test server.  

### Michał Salamon - frontend developer. 
He is responsible for the communication in the team. He is also responsible for the weekly meetings of the team. His job is to ensure communication with dr. Bartosz Jabłoński on the highest level. 



## 3. Frontend Technologies.
### Description
On the Frontend side we'll build a Single Page Application (SPA) in the advanced [AureliaJS Framework](http://aurelia.io/). This part of our project will cover the User Interface and provide the best User Experience. 

### Aurelia seed
* [Aurelia CLI](https://github.com/aurelia/cli)

### Package Manager
* [Node Package Manager (NPM)](https://www.npmjs.com/)

### JS Pre-processor (Transpiler)
* [TypeScript](https://www.typescriptlang.org/)

### Linter
* [TSLint](https://palantir.github.io/tslint/)

### Bundler
* [RequireJS](http://requirejs.org/)

### Taskrunner
* Aurelia CLI's configured [Gulp](http://gulpjs.com/)

### Javascript parser/compressor/beautifier
* [UglifyJS](https://github.com/mishoo/UglifyJS)

### CSS Pre-processor
* [Sass/SCSS](http://sass-lang.com/)

### CSS Framework
* [Bootstrap](http://getbootstrap.com/)

## 4. Backend Technologies.
### Description
Backend will be completely separated from front-end in form of HTML pages covered with CSS and JavaScript. 
This part of application will focus on being efficient, reliable and able to take many requests at once. 
It will be written in ASP.NET technology involving brand-new variant of this framework - ASP.NET Core, 
which can be executed on every platform - Mac, Linux and Windows. 

### ASP.NET Core 
* C# programming language
* Web Service scheme - REST API
* Grunt based Nuget packages management 

### Database
* MSSQL on SQL Express
* Entity Framework with Code-First method

### Other
* Microsoft Identity package for User Accounts and Authentication
* Amazon Web Services as deployment service
* Team Services (Visual Studio Online) as Continous Integration system for builds
 

## 5. Important urls.

_Repository on GitHub_: https://github.com/GryczkaMagdalena/HMS

_Kanban board_: https://hotelmenagamentsystem.visualstudio.com/HotelManagementSystem/_backlogs