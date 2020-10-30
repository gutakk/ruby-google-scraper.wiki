# Available APIs on Ruby Google Scraper app

## Sign up
- Method: `POST`
- URL: `/api/v1/users`
- Header: `Content-Type: application/json`
- Body:
  ```js
  {
    "username": <username>,
    "password": <password>,
    "password_confirmation": <password_confirmation>
  }
  ```
- Example Possible Response
  - 201 Created
    ```js
    {
      "messages": "Account was successfully created",
      "data": {
        "id": 1,
        "username": "test",
        "created_at": "2020-10-29T09:50:14.407Z",
        "updated_at": "2020-10-29T09:50:14.407Z"
      }
    }
    ```
  - 400 Bad Request
    ```js
    {
      "messages": "Account was unsuccessfully created",
      "reasons": [
        "Username has already been taken"
      ]
    }
    ```

***

## Sign in (Request for access token)
- Method: `POST`
- URL: `/oauth/token`
- Header: `Content-Type: application/json`
- Body (user credentials):
  ```js
  {
      "client_id": <client_id>,
      "client_secret": <client_secret>,
      "grant_type": "password",
      "username": <username>,
      "password": <password>
  }
  ```
- Body (refresh token):
  ```js
  {
      "client_id": <client_id>,
      "grant_type": "refresh_token",
      "client_secret": <client_secret>,
      "refresh_token": <refresh_token>
  }
  ```
- Example Possible Response
  - 200 OK
    ```js
    {
      "access_token": "eR_syrLgxcW6uoTEoQdadiu87KH2Wnpudpd2pXYN7Rg",
      "token_type": "Bearer",
      "expires_in": 7200,
      "refresh_token": "RGtoZRsbX3Npz_1ABHxAoM_yrInUsMdnWUH5_orI6SA",
      "created_at": 1603969435
    }
    ```
  - 401 Unauthorized
    ```js
    {
      "error": "invalid_client",
      "error_description": "Client authentication failed due to unknown client, no client authentication included, or unsupported authentication method."
    }
    ```

***

## Sign out (Revoke access token)
- Method: `POST`
- URL: `/oauth/revoke`
- Header: `Content-Type: application/json`
- Body:
  ```js
  {
    "client_id": <client_id>,
    "client_secret": <client_secret>,
    "token": <access_token>
  }
  ```
- Example Possible Response
  - 200 OK
  - 403 Forbidden
    ```js
    {
      "error": "unauthorized_client",
      "error_description": "You are not authorized to revoke this token"
    }
    ```

***

## Fetch keywords
- Method: `GET`
- URL: `/api/v1/keywords`
- Header: `Authorization: Bearer <access_token>`
- Example Possible Response
  - 200 OK (keywords are ascending ordered)
    ```js
    [
      {
        "id": 4,
        "user_id": 2,
        "keyword": "Cristiano Ronaldo",
        "created_at": "2020-10-29T11:26:20.942Z",
        "updated_at": "2020-10-29T11:26:22.310Z",
        "status": "completed",
        "top_pos_adwords": 0,
        "adwords": 0,
        "non_adwords": 9,
        "links": 127,
        "html_code": <google_html_code>,
        "top_pos_adword_links": [],
        "non_adword_links": [
          "https://en.wikipedia.org/wiki/Cristiano_Ronaldo",
          "https://www.instagram.com/cristiano/?hl=th"
        ],
        "failed_reason": null
      },
      {
        "id": 2,
        "user_id": 2,
        "keyword": "Eden Hazard",
        "created_at": "2020-10-29T11:26:20.942Z",
        "updated_at": "2020-10-29T11:26:22.027Z",
        "status": "completed",
        "top_pos_adwords": 0,
        "adwords": 0,
        "non_adwords": 2,
        "links": 128,
        "html_code": <google_html_code>
        "top_pos_adword_links": [],
        "non_adword_links": [
          "https://en.wikipedia.org/wiki/Eden_Hazard",
          "https://www.instagram.com/hazardeden_10/?hl=th"
        ],
        "failed_reason": null
      }
    ]
    ```
  - 401 Unauthorized
    ```js
    {
      "messages": "The client is not authorized to perform this request using this method.",
      "reasons": <reasons_string>
    }
    ```
- Response Explanation
  - Status
    - `in_queue`: Keyword is in the job queue
    - `completed`: Scrap from google successfully
    - `failed`: Scrap from google unsuccessfully

***

## Fetch keyword scraping result
- Method: `GET`
- URL: `/api/v1/keywords/<keyword_id>`
- Header: `Authorization: Bearer <access_token>`
- Example Possible Response
  - 200 OK
    ```js
    {
      "id": 4,
      "user_id": 2,
      "keyword": "Cristiano Ronaldo",
      "created_at": "2020-10-29T11:26:20.942Z",
      "updated_at": "2020-10-29T11:26:22.310Z",
      "status": "completed",
      "top_pos_adwords": 0,
      "adwords": 0,
      "non_adwords": 9,
      "links": 127,
      "html_code": <google_html_code>,
      "top_pos_adword_links": [],
        "non_adword_links": [
          "https://en.wikipedia.org/wiki/Cristiano_Ronaldo",
          "https://www.instagram.com/cristiano/?hl=th"
        ],
      "failed_reason": null
    }
    ```
  - 401 Unauthorized
    ```js
    {
      "messages": "The client is not authorized to perform this request using this method.",
      "reasons": <reasons_string>
    }
    ```

***

## Upload CSV File
- Method: `POST`
- URL: `/api/v1/keywords`
- Header: `Authorization: Bearer <access_token>`
- Body: `form with path to your file`
- Example Possible Response
  - 200 OK
    ```js
    {
      "messages": "CSV uploaded successfully"
    }
    ```
  - 400 Bad Request
    ```js
    {
      "messages": "CSV uploaded unsuccessfully",
      "reasons": <reasons_string>
    }
    ```