# Getting Started with the React Todo-list

## Setup

1. Clone the project from https://github.com/EliasBN/todo

`$ git clone git@github.com:EliasBN/todo.git` with SSH  
`$ git clone https://github.com/EliasBN/todo.git` with HTTPS

2. This will of course give you both the front- and backend. Navigate into the frontend app.
   `cd frontend`

3. Install all dependencies using NPM
   `npm install`

4. (If you are using our backend) add a proxy in package.json to http://localhost:8080. This ensures that you proxy the backend.

5. Run a local development server
   `npm start`



This is everything you need to do if you want to run the application. If you however want to also setup your application with "proper" Crud and database connectivity then you can follow the [backend-guide](https://github.com/EliasBN/todo/blob/elias/guides/backend.md).

## What it looks like

![](https://i.gyazo.com/d6fdb6d0a3f85445d4fec562e2b3ace9.png)

## More info

If you run the code in FrontendOnly, you are supposed to get the frontend without the dependencies to the backend for data. (Warning: Keep in mind that this is a really early build, and some functions does not work properly). Since data is not really stored anywhere, it will delete items early and frequently.