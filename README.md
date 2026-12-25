# Postman API Testing: E-Commerce Flow

Hands-on API testing of an e-commerce workflow in Postman against the public DummyJSON API: authentication, request chaining, validation and automation.



## What this project demonstrates
- Complete flow: Login -> Profile -> Products -> Add to Cart -> Validate Cart
- Dynamic data: token, productID and cartID extracted from responses into environment variables
- Bearer-token authorization
- Assertions on status codes, list length and business rules (cart total above 0)
- Negative testing: missing token, invalid token, unknown product, zero quantity
- Execution with the Collection Runner and Newman; CI with GitHub Actions

## Tech stack
Postman, JavaScript (test scripts), GitHub Actions

## Request flow
1. POST /auth/login -> save token
2. GET /auth/me -> bearer auth check
3. GET /products -> assert list not empty, save first id as productID
4. GET /products/{{productID}} -> assert matching product
5. POST /carts/add -> assert 201 and products.length > 0, save cartID
6. GET /carts/{{cartID}} -> assert 200 and total > 0

## Negative scenarios
| Scenario | Expected result |
| --- | --- |
| No token on /auth/me | <actual status> |
| Invalid token | <actual status> |
| Unknown product ID | <actual status> |
| Quantity 0 | <actual response> |

## Known limitation
DummyJSON does not persist created carts, so the cart-retrieval request uses an existing cart ID.

## How to run
In Postman: import the collection and environment from this repository, select the environment and run the collection.

From the command line:
newman run collection/ecommerce-api-flow.postman_collection.json -e environment/dummyjson.postman_environment.json

## What I learned
- Passing data between requests with environment variables
- Debugging with the Postman Console (my first login call returned 404 because of a path typo)
- Why tokens must never be committed to a public repository

## Author
Sunil, QA Engineer.postman, api-testing, qa-automation. 
LinkedIn:https://www.linkedin.com/in/sunil-kumar-singh-298a141a2/
