# Assignment 4 API Testing

# Overview
This assignment focuses on performing functional API testing using Postman and basic performance testing using Apache JMeter. The objective is to validate API requests and responses, verify HTTP status codes, create automated API tests, and evaluate API performance using multiple virtual users.

# Tasks Completed
* Set up a Postman workspace and created an API testing collection.
* Tested GET API endpoints.
* Tested POST API endpoints.
* Tested PUT API endpoints.
* Tested DELETE API endpoints.
* Created automated Postman tests for:
   * Status code validation.
   * Response time validation.
   * Response structure validation.
   * Response field and value validation.
* Created a basic performance test plan in Apache JMeter.
* Configured a Thread Group with 10 users, 5-second ramp-up, and 5 loops.
* Configured an HTTP Request Sampler for the JSON Placeholder API.
* Used View Results Tree and Summary Report listeners.
* Analyzed response time, throughput, and error rate.

  ## How to Run the Tests

### Postman Tests

1. Install and open **Postman**.
2. Create a Workspace.
3. Create a Collection.
4. Select the required API request.
5. Click **Send** to execute the request.
6. Open the **Test Results** section to verify the automated test results.

### JMeter Performance Test

1. Install and open **Apache JMeter**.
2. Create a Test Plan.
3. Select the **Thread Group** and verify the test configuration:

   * Threads (Users): 10
   * Ramp-Up Period: 5 seconds
   * Loop Count: 5
4. Select the **HTTP Request** sampler and verify the API endpoint.
5. Click **Start** to run the performance test.
6. Open **View Results Tree** to check individual request results.
7. Open **Summary Report** to analyze:

   * Response Time
   * Throughput
   * Error Rate


