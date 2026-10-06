## API Endpoints

### PRODUCTS `/api/v1/products`

| Method | Endpoint | Description | Role | Response |
|---|---|---|---|---|
| GET | `/products` | Get all products list first page | Public | `Page<ProductDTOResponse>` |
| GET | `/products?page={number}` | Get all products list next pages | Public | `Page<ProductDTOResponse>` |
| GET | `/products/{id}` | Get specific product by `id` | Public | `ProductDTOResponse` |
| GET | `/products?category={CATEGORY}` | Get all products of a category | Public | `Page<ProductDTOResponse>` |
| GET | `/products/administration` | Get all products including not available | ADMIN | `Page<ProductDTOResponse>` |
| POST | `/products` + `ProductDTORequest` | Create new product | ADMIN | `ProductDTOResponse` |
| PATCH | `/products/{id}` + `ProductDTOPatchRequest` | Update product or its status | ADMIN | `ProductDTOResponse` |

### ORDERS `/api/v1/orders`

| Method | Endpoint | Description | Role | Response |
|---|---|---|---|---|
| GET | `/orders` | Get all orders list | ADMIN | `List<OrderDTOResponse>` |
| GET | `/orders/{id}` | Get specific order by `id` | CUSTOMER (owner), ADMIN, COOK, DELIVERY | `OrderDTOResponse` |
| GET | `/orders/pay/{id}` | Get payment | CUSTOMER (owner), ADMIN | PDF file of ticket |
| GET | `/orders/open` | Get all orders with `orderStatus != OrderStatus.DELIVERED` | ADMIN, COOK, DELIVERY | `List<OrderDTOResponse>` |
| GET | `/orders/unpaid` | Get all orders with `paid == false` | ADMIN, COOK, DELIVERY | `List<OrderDTOResponse>` |
| POST | `/orders` + `OrderDTORequest` | Create new order | CUSTOMER | `OrderDTOResponse` |
| PATCH | `/orders/{id}` + `{"orderStatus": "INPROGRESS"}` | Update specific status of order | COOK, DELIVERY, ADMIN | `OrderDTOResponse` |
| DELETE | `/orders/{id}` | Delete order | ADMIN | Empty response |

### USERS `/api/v1/users`

| Method | Endpoint | Description | Role | Response |
|---|---|---|---|---|
| GET | `/users` | Get all users list | ADMIN | `List<UserDTOResponse>` |
| GET | `/users/{id}` | Get specific user by `id` | ADMIN | `UserDTOResponse` |
| GET | `/users/customers` | Get all users with `userType == UserType.CUSTOMER` | ADMIN | `List<UserDTOResponse>` |
| GET | `/users/delivery` | Get all users with `userType == UserType.DELIVERY` | ADMIN | `List<UserDTOResponse>` |
| GET | `/users/cooks` | Get all users with `userType == UserType.COOK` | ADMIN | `List<UserDTOResponse>` |
| GET | `/users/admins` | Get all users with `userType == UserType.ADMIN` | ADMIN | `List<UserDTOResponse>` |
| GET | `/users/search?name={param}` | Search users by name (contains request string) | ADMIN | `List<UserDTOResponse>` |
| POST | `/users` + `UserDTORequest` | Create new user (registration) | Public | `UserDTOResponse` |
| PATCH | `/users/{id}` + `UserDTORequest` | Update specific user data | ADMIN, self | `UserDTOResponse` |
| DELETE | `/users/{id}` | Delete user | ADMIN, self | Empty response |

### INVOICES `/api/v1/invoices`

| Method | Endpoint | Description | Role | Response |
|---|---|---|---|---|
| GET | `/invoices` | Get all bills list | ADMIN | `List<InvoiceDTOResponse>` |
| GET | `/invoices/pdf` | Get PDF summary | ADMIN | PDF file |
| GET | `/invoices/summary` | Get summary JSON data | ADMIN | `SummaryDTOResponse` |

### AUTH `/api/v1/auth`

| Method | Endpoint | Description | Role | Response |
|---|---|---|---|---|
| — | — | *TBD* | Public | — |

- GET /api/v1/summary response example:
    
    ```json
    {
    	"summary": {
    		"total": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		},
    		"online": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		},
    		"onsite": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		}
    	}
    }
    ```