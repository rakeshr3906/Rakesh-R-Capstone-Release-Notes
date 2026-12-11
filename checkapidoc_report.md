# API Documentation Check: Create A New Order

Source: `/Users/dhanrak/Documents/Training/TWTAI-Batch4/sample-docs/orders-api.md`
Report type: Brief

| Section | Status | Finding | Recommended Fix |
|---------|--------|---------|----------------|
| 1. Endpoint description | Partial | The title and first paragraph say what the endpoint does, but the HTTP method and path are not stated. The paragraph is one long sentence and does not say when a developer should call it. | State the method and path (for example, `POST /orders`) in the first line. Split the paragraph into short sentences and add one line on when to use the endpoint. |
| 2. Authentication requirements | Missing | The document does not say how callers authenticate or what credentials they need. | Add a section that names the auth scheme (for example, Bearer token or API key), how to obtain credentials, and the required header. |
| 3. Request parameters | Partial | Four parameters are listed (`customer_id`, `items`, `coupon`, `notes`), but none has a type, a required or optional flag, or a useful description. Descriptions such as "the customer" and "notes" do not explain the value. | Use a table with Name, Type, Required, and Description columns. Describe each value, including the expected format of `customer_id` and the structure of `items`. |
| 4. Response format | Missing | The response section says only that "a JSON object is returned." It lists no fields, types, or descriptions. | List each response field with its type and meaning. Include the order ID and status fields, and show the structure in a JSON example. |
| 5. Error codes | Missing | No error codes, meanings, or resolutions are documented. | Add a table of HTTP status codes and error responses with Code, Meaning, and Resolution columns. Cover at least validation errors, authentication errors, and server errors. |
| 6. Working example | Missing | The only example is `curl https://api.example.com/orders`. It has no HTTP method, headers, or request body, and it shows no response. A junior developer cannot run it. | Add a complete request (method, headers, JSON body with real sample values) and the matching JSON response. Keep the existing code sample unchanged and add the missing parts beside it. |

This document needs major revision because it is missing the authentication, error code, and response sections, and the request parameters and example are too incomplete for junior developers to use the endpoint.
