# Solutions:

## API Level (hascoapi): 
At the API level, the tests should validate the connectivity between the hascoapi application and the Fuseki database. Using Java 11 and Selenium 4.26, you can execute SPARQL queries and update operations directly on the endpoint configured in the hascoapi_fuseki container, ensuring the database responds correctly and that the assembler configuration (hascoapi_assembler.ttl) is properly set. 

 

## Hascorepo Level (BE and containers): 
At the hascorepo level, the tests should verify that the hascoapi_fuseki and hascoapi_fuseki_yasgui containers are running and accessible. This involves checking that the services respond correctly on their mapped ports and that the Nginx proxy in the fuseki-yasgui container forwards requests to Fuseki, confirming that the entire backend layer is operational and communicating as expe 

 

## Frontend Level (Drupal): 
At the frontend level, the tests simulate user access through a browser, using Selenium to interact with the Drupal interface and confirm that features relying on backend communication work properly. Additionally, you should validate basic connectivity with backend services by pinging the IPs and exposed ports (3030 for Fuseki and 8888 for YASGUI), ensuring the frontend can successfully connect to the backend and supporting services. 