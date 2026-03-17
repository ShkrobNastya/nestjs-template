Create an application, the application should operate with the following resources:  
  interface User {  
    id: string; // uuid v4  
    login: string;  
    password: string;  
    createdAt: number; // timestamp of creation  
    updatedAt: number; // timestamp of last update  
     }  
  interface Category {  
    id: string; // uuid v4  
    name: string;  
     }  
  interface Product {  
    id: string; // uuid v4  
    name: string;  
    description: string;  
    price: number; // decimal number  
    stock: number; // integer number  
    categoryId: string | null; // refers to Category  
    createdAt: number; // timestamp of creation  
     }  
  interface Order {  
    id: string; // uuid v4  
    userId: string;  
    status: pending | paid | completed | cancelled;  
    items: OrderItem[];  
    createdAt: number; // timestamp of creation  
     }  
  interface OrderItem {  
    id: string; // uuid v4  
    orderId: string;  
    productId: string;  
    quantity: number; // integer number  
    price: number; // decimal number  
     }

1. REST service
Users 
GET /users - get all users

- return status code 200 and all users records
GET /users/:id - get single user by id
- return status code 200 and record with id === userId if it exists
- return status code 400 and corresponding message if userId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === userId doesn't exist
POST /users - create user (following DTO should be used)
  interface CreateUserDto {
login: string;
password: string;
  }
- return status code 201 and newly created record if request is valid
- return status code 400 and corresponding message if request body does not contain required fields
PUT /users/:id - update user's password  (with attributes):
interface UpdatePasswordDto {
oldPassword: string; // previous password
newPassword: string; // new password
}
- return status code 200 and updated record if request is valid
- return status code 400 and corresponding message if userId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === userId doesn't exist
- return status code 403 and corresponding message if oldPassword is wrong
DELETE /users/:id - delete user
- return status code 204 if the record is found and deleted
- return status code 400 and corresponding message if userId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === userId doesn't exist
Categories
GET /categories - get all categories
- return status code 200 and all categories records
GET /categories/:id - get single category  by id
- return status code 200 and record with id === categoryId if it exists
- return status code 400 and corresponding message if categoryId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === categoryId doesn't exist
POST /categories - create new category
- return status code 201 and newly created record if request is valid
- return status code 400 and corresponding message if request body does not contain required fields
PUT /categories/:id - update category info
- return status code 200 and updated record if request is valid
- return status code 400 and corresponding message if categoryId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === categoryId doesn't exist
DELETE /category/:id - delete category
- return status code 204 if the record is found and deleted
- return status code 400 and corresponding message if categoryId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === categoryId doesn't exist
Products 
GET /products - get all products 
- return status code 200 and all products records
GET /products/:id - get single product by id
- return status code 200 and record with id === productId if it exists
- return status code 400 and corresponding message if productId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === productId doesn't exist
POST /products - create new product
- return status code 201 and newly created record if request is valid
- return status code 400 and corresponding message if request body does not contain required fields
PUT /products/:id - update product info
- return status code 200 and updated record if request is valid
- return status code 400 and corresponding message if product is invalid (not uuid)
- return status code 404 and corresponding message if record with id === productId doesn't exist
DELETE /products/:id - delete product
- return status code 204 if the record is found and deleted
- return status code 400 and corresponding message if productId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === productId doesn't exist
Orders 
GET /orders - get all orders
- return status code 200 and all orders records
GET /orders/:id - get single order by id
- return status code 200 and record with id === orderId if it exists
- return status code 400 and corresponding message if orderId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === orderId  doesn't exist
POST /orders - create new order
- return status code 201 and newly created record if request is valid
- return status code 400 and corresponding message if request body does not contain required fields
PUT /orders/:id - update order info
- return status code 200 and updated record if request is valid
- return status code 400 and corresponding message if orderId is invalid (not uuid)
- return status code 400 and corresponding message if status value is invalid
- return status code 404 and corresponding message if record with id === orderId  doesn't exist
DELETE /orders/:id - delete order
- return status code 204 if the record is found and deleted
- return status code 400 and corresponding message if orderId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === orderId doesn't exist
Order Items 
GET /orders/:orderId/items - get all order items
- return status code 200 and all order items records
- return status code 400 and corresponding message if orderId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === orderId doesn't exist
GET /orders/:orderId/items/:id- get single order item by id
- return status code 200 and record with id === itemId if it exists
- return status code 400 and corresponding message if iorderId or itemId is invalid (not uuid)
- return status code 404 and corresponding message if record with id === itemId doesn't exist
POST /orders/:orderId/items - create new order item
  interface CreateOrderItemDto {
productId: string;
quantity: number;
  }
- return status code 201 and newly created record if request is valid
- return status code 400 and corresponding message if orderId is invalid (not uuid)
- return status code 400 and corresponding message if request body does not contain required fields
- return status code 403 and corresponding message if order status is not pending
- status code 404 and corresponding message if record with id === orderId doesn't exist
PUT /orders/:orderId/items/:id - update item quantity
  interface UpdateOrderItemDto {
quantity: number;
  }
- return status code 200 and updated record if request is valid
- return status code 400 and corresponding message if orderId or itemId is invalid (not uuid)
- return status code 403 and corresponding message if order status is not pending 
- return status code 404 and corresponding message if record with id === itemId doesn't exist
DELETE /orders/:orderId/items/:id – remove item from order
- return status code 204 if the record is found and deleted
- return status code 400 and corresponding message if orderId or itemId  is invalid (not uuid)
- return status code 403 and corresponding message if order status is not pending 
- return status code 404 and corresponding message if record with id === itemId doesn't exist
Install Docker.
Use PostgreSQL database to store REST service data (Users, Products, …).
Use Typeorm with Nest.js to store and update data.
An application/json format should be used for request and response body.
Do not put everything in one file - use a separate file for application creation (bootstrapping), for controllers (routers) and code related to business logic. Also split files to different modules depends on a domain (user-related, artist-related, etc...).
User's password should be excluded from server response.
PORT value is stored in .env file.
Incoming requests should be validated.
To generate all entities ids use Node.js randomUUID.
2)Authentication and Authorization
User can login with personal login & password, server returns response with Access token and Refresh token.
Refresh token helps to get new pair Access/Refresh tokens. User now should use valid Access token to access resources. When the Access token is expired, user can't use it anymore
Signup 
POST auth/signup - send login and password to create a new user
- return status code 201 and corresponding message if dto is valid
- return status code 400 and corresponding message if dto is invalid (no login or password, or they are not a strings)
Login
POST auth/login - send login and password to get Access token and Refresh    token 
- return status code 200 and tokens if dto is valid
- return status code 400 and corresponding message if dto is invalid (no login or password, or they are not a strings)
- return status code 403 and corresponding message if authentication failed (no user with such login, password doesn't match actual one, etc.)
Refresh
POST auth/refresh - send refresh token in body as { refreshToken } to get new pair of Access token and Refresh token
- return status code 200 and tokens in body if dto is valid
- return status code 401 and corresponding message if dto is invalid (no refreshToken in body)
- return status code 403 and corresponding message if authentication failed (Refresh token is invalid or expired)
Once POST /auth/signup accepts password property, it is replaced with hash (for example, you can use bcrypt package or its equivalent like bcryptjs) for password encryption, no raw passwords should be in database (NB! Password should remain hashed after any operation with service).
JWT Access token should contain userId and login in a payload and has expiration time (expiration time of Refresh token should be longer, than Access token).
The JWT Access token should be added in HTTP Authorization header to all requests that requires authentication. Proxy all the requests (except auth/signup, auth/login, /doc, /) and check that HTTP Authorization header has the correct value of JWT Access token.HTTP authentication must follow Bearer scheme:
Authorization: Bearer 
In case of the HTTP Authorization header in the request is absent or invalid or doesn’t follow Bearer scheme or Access token has expired, further router method execution should be stopped and lead to response with HTTP 401 code and the corresponding error message.
Secrets used for signing the tokens should be stored in .env file.

