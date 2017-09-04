# Intro

This page contains all the information related to the API, such as routes, req & res samples, error types, etc.

## Endpoint
The API base path will be `/api`. Ej: http://localhost:3000/api

## Authentication
For this project we are going to use JWT.

## Users
**Description:** Get a list of all users. Accessible for admin level only.  
**Route:** /api/users  
**Method:** GET  

***

**Description:** Register new user.  
**Route:** /api/users  
**Method:** POST  
**Payload:**    
```
{
    email: 'somevalue@domain.com',
    password: 'somepwd'
}
```

***

**Description:** Update password   
**Route:** /api/users/:id    
**Method:** PUT   
**Payload:**    
```
{
    currentpassword: 'currentpwd',
    newpassword: 'newpassword',
    newpasswordconfirm: 'newpassword'
}
```

***

**Description:** Get a particular user. Accessible for admin level only.  
**Route:** /api/users/:id    
**Method:** GET   

***

**Description:** Login to get a token which will be use to all private resources.  
**Route:** /api/users/login    
**Method:** POST   
**Payload:**    
```
{
    email: 'user@domain.com',
    password: 'password'
}
```

***    

## Expenses
**Description:** Create an expense.  
**Route:** /api/expenses    
**Method:** POST   
**Payload:**    
```
{
    name: 'Coffe',
    amount: 4.5,
    date: 123123231, //timestamp
    labels: [
        'Coffe',
        'Personal'
    ]
}
```
***     

**Description:** Update an expense.  
**Route:** /api/expenses/:id    
**Method:** PUT   
**Payload:**    
```
{
    name: 'Coffe',
    amount: 4.5,
    date: 123123231, //timestamp
    labels: [
        'Coffe',
        'Personal'
    ]
}
```

***     

**Description:** Get an expense.  
**Route:** /api/expenses/:id    
**Method:** GET   

***

**Description:** Get a list of expenses by a date range and by any label (optional).  
**Route:** /api/expenses/:from/:to/?:lab    
**Method:** GET   
