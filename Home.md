# Final ETE Inventory Project

## Technologies Stack
* Nuxt.js (Frontend/Client)
* Node.js (Backend/Server)
* MySQL (Database)

## Database Structure
### Employee (employee)

| Column Name |  Type |  Nullable |  Key  |
|-------------|-------|-----------|-------|
| employee_id  | varchar(36)  | N  |  P  |
| first_name |  varchar(255) |  N |  -  |
| last_name |  varchar(255) |  N |  -  |
| phone_no | varchar(10)  |  Y |  - |
| email | varchar(255)  |  Y |  U |
| created_timestamp | timestamp  |  Y |  - |
| updated_timestamp | timestamp  |  Y |  - |

### Product

| Column Name       | Type         | Nullable | Key |
|-------------------|--------------|----------|-----|
| product_id        | varchar(36)  | N        | P   |
| name              | varchar(255) | N        | -   |
| color_id          | varchar(36)  | Y        | F   |
| amount            | int(12)      | N        | -   |
| price             | int(12)      | N        | -   |
| category_id       | varchar(36)  | Y        | F   |
| created_timestamp | timestamp    | Y        | -   |
| updated_timestamp | timestamp    | Y        | -   |


