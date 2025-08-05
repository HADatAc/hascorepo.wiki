# Solution 1: Using Java HTTP Connection Test via Selenium Test Class 

## Purpose 

This test verifies if the backend API is reachable at the network level, by performing a direct HTTP HEAD request from within the test class. It does not rely on frontend execution or JavaScript, and it is immune to frontend-layer issues like CORS or browser restrictions. 

Although implemented inside a Selenium-based test class, the connectivity check itself is performed using Java’s native HttpURLConnection, making it fast and reliable for checking backend availability. 

 
 

## Key Features 

Performs a direct HTTP HEAD request to BACKEND_URL . 

Verifies if the backend responds with HTTP 200 OK or any valid 2xx–4xx response (indicating that it's up). 

Completely bypasses CORS issues or frontend browser limitations. 

Integrated into the Selenium-based test suite for consistency, but does not open a browser or run JavaScript. 

Useful for CI pipelines or environments where minimal connectivity checks are needed. 

 

 

 

# Solution 2: Simple Java HTTP Connection Test (No Browser Used) 

 ## Purpose 

This test is a lightweight and fast check using plain Java. It attempts to connect to the backend API using a basic HttpURLConnection. It doesn’t simulate a real frontend, but it’s useful in CI pipelines or as a fallback sanity check. 

 ## Key Features 

Sends a direct GET request to BACKEND_URL. 

If response code is 2xx or 3xx, it's considered reachable. 

Fast to run and does not require Selenium or browser context. 