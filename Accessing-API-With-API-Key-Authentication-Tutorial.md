# API Security Enhancement

## Overview

This guide explains how to access the secured API endpoints in the Django REST Framework (DRF) application using API Key Authentication. All API requests must include a valid API key in the request headers.

## Prerequisites

- A valid API key set in the environment variable: `SECRET_API_KEY`
- An API endpoint requiring authentication

## Setting API Key

Before making requests, ensure the API key is stored securely as an environment variable:

```sh
export SECRET_API_KEY='your-secret-api-key'
```

## Making API Requests

### 1. Using cURL

To make a request with cURL, include the `X-API-KEY` header:

```sh
curl -H "X-API-KEY: your-secret-api-key" http://127.0.0.1:8000/cases/locations/
```

### 2. Using Postman

1. Open Postman.
2. Create a new request.
3. Set the request method (e.g., GET, POST).
4. Enter the API URL: `http://127.0.0.1:8000/cases/locations/`.
5. Navigate to the **Headers** tab.
6. Add a new header:
   - **Key:** `X-API-KEY`
   - **Value:** `your-secret-api-key`
7. Click **Send** and check the response.

### 3. Using Next.js

For Next.js applications, API requests can be made using `fetch` or `axios`:

#### Using `fetch`

```javascript
export async function getCaseLocations() {
    const response = await fetch('http://127.0.0.1:8000/cases/locations/', {
        headers: {
            'X-API-KEY': 'your-secret-api-key'
        }
    });
    if (!response.ok) {
        throw new Error('Failed to fetch case locations');
    }
    return response.json();
}
```

#### Using `axios`

```javascript
import axios from 'axios';

export async function getCaseLocations() {
    try {
        const response = await axios.get('http://127.0.0.1:8000/cases/locations/', {
            headers: {
                'X-API-KEY': 'your-secret-api-key'
            }
        });
        return response.data;
    } catch (error) {
        console.error('Error fetching case locations:', error);
        throw error;
    }
}
```


## Expected Responses

The API may return different responses based on various scenarios:

- **Valid API Key**  
  - **Status Code:** `200 OK`  
  - **Response:** Data Returned  

- **Missing API Key**  
  - **Status Code:** `403 Forbidden`  
  - **Response:** `{ "detail": "Invalid API Key" }`  

- **Invalid API Key**  
  - **Status Code:** `403 Forbidden`  
  - **Response:** `{ "detail": "Invalid API Key" }`  

- **No case locations found**  
  - **Status Code:** `404 Not Found`  
  - **Response:** `{ "error": "No case locations found" }`  

- **Unexpected error**  
  - **Status Code:** `500 Internal Server Error`  
  - **Response:** `{ "error": "An unexpected error occurred. Please try again later." }`  

Make sure to handle these responses properly in your application to ensure a smooth user experience.



## Next Steps

- Ensure all environments have the correct `SECRET_API_KEY` set.
- Merge this branch into `main` to enforce API security.
- Monitor API logs for unauthorized access attempts.

---

