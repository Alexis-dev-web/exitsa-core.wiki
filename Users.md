* Get users

    ### Endpoint 
    ```
        "GET":  "/api/users"
    ```

    ### Headers
    ```
        "Authorization": "Bearer Token"
    ```
    ### Params
    ```
        "page": "number",
        "limit": "number",
        "email": "string",
        "gender": "string", //M or F
    ```

    ### Response 
        1.- Successful
            code: 200,
            response: [{
                 "id": "string",
                  "first_name": "string",
                  "last_name": "string",
                  "second_last_name":"string,
                  "password": "string",
                  "email": "string",
                  "phone":"string",
                  "birthday":"date,
                  "gender":"choice", // M=MALE F=FEMALE
                  "is_active": "boolean",
                  "is_superuser":"boolean",
                  "last_login":"datetime",
                  "created_at": "datetime",
                  "updated_at": "datetime",
                  "deleted_at": "datetime"
            }]
        2.- Failure (Authentication)
            "code": 401,
            "example": {
                "message": "Authentication expired"
            }
        3.- Failure (Bad request)
            "code": 400,
            "example": {
                "message": {
                  "user_id": [
                     "message"
                   ]
                 }
            }
         4.- Failure (PERMISSION)
            "code": 403,
            "example": {
                "message"
            }