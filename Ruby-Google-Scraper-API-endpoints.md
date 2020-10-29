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
- Possible Response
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
      "reasons": [<list_of_reasons>]
    }
    ```

***

## Sign in (Request for access token)
- Method: `POST`
- URL: `/oauth/token`
- Header: `Content-Type: application/json`
- Body:
  ```js
  {
      "client_id": <client_id>,
      "client_secret": <client_secret>,
      "username": <username>,
      "password": <password>,
      "grant_type": "password"
  }
  ```
- Possible Response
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
      "error": <error_type_string>,
      "error_description": "Client authentication failed due to unknown client, no client authentication included, or unsupported authentication method."
    }
    ```