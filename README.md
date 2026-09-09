## KeyCloak OAuth2 Demo
### Integrated into a product catalog API
This project is an intro into Keycloak and microservices as it uses two projects that need to be running at the same time in order to work and can do so with Docker. This project is functionally a second part to my Spring Boot inventory management project since it also uses OAuth2, while this one uses client credentials flow. 
***
### Description of the project
This project features a product catalog API and a catalog client. The client authenticates with Keycloak using the client ID and secret. Once Keycloak issues a token, the user can use the client to POST a product to the API. The API then validates the token and saves the product. The client can also GET request the API with a fresh token and retrieve the data. 
***
### Prerequisites
- Java 25  
- Maven
- Docker Desktop (https://docker.com/products/docker-desktop)
- Keycloak
#### Run command for Keycloak
docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:latest start-dev

#### KeyCloak Setup
1. Visit http://localhost:8080 and log in with admin/admin
2. Create a realm named: inventory-realm
3. Create a client with:
* Client ID: catalog-client
* Client authentication: ON
* Service accounts roles: ON
4. Copy the client secret from the credentials tab
***
### Configuration
Copy application-example.properties to application.properties in both projects and fill in client secret and URLs before running
***
### How to Run
1. Start Keycloak(Docker command listed above)
2. Complete Keycloak setup
3. Run Product Catalog API:
cd product-catalog-api  
mvn spring-boot:run
4. Run Catalog Client:  
cd catalog-client  
mvn spring-boot:run
***
### Endpoints  
Product Catalog API (port 8082):  
GET /products - retrieves all products (requires valid token)  
POST /products - add a product (requires valid token)  

Catalog Client (port 8083):  
GET /call-catalog - fetches products from catalog API using Keycloak token  
POST /add-product - adds a product to catalog API using Keycloak token  
***
### Testing  
The /add-product endpoint has a "laptop" product hardcoded in for demonstration. To add your own products, use Postman to send to POST request to the Product Catalog API with a valid token.  

#### Getting a token through Postman  
1. Open Postman and create a new request
2. Select OAuth2.0 under the authorization tab
3. Set grant type to client credentials
4. Token URL: http://localhost:8080/realms/inventory-realm/protocol/openid-connect/token
5. Client ID: catalog-client  
6. Client secret: your secret from Keycloak
7. Get new access token, then use it

#### POST request body format  
Send to http://localhost:8082/products with the token attached:  
{  
"name": "product name",  
"category" : "product category",  
"price": 0.00  
}  

Name and Category must be in double quotes, price should be a double.  

#### Viewing products  
GET http://localhost:8082/products with the token attached, or visit http://localhost:8083/call-catalog in your browser which handles authentication automatically.  
***
### Notes
- The project has no frontend, so when you go to http://localhost:8083/call-catalog you'll see a black screen with raw JSON showing your products in brackets. I decided for the purposes of this project this was fine since it is strictly a demonstration of client credentials flow in OAuth2. 
- Make sure to make the application.properties file in src/main/resources for each project file.


