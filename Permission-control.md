# Permission control
This project is token-based. Authentication and Permission control is done by token comparison. The format of token should be in the Header of request  
```
Assume the token one got from server is 9c4e088f69d431e3fd2a7e072ab8edeca93d4a59
The request Header should contain 
Authorization: Token 9c4e088f69d431e3fd2a7e072ab8edeca93d4a59
```

To create a token for a user, use /rest-auth/login/(**POST**) api, to destroy a token, use/rest-auth/logout/(**POST**) api  


* /rest-auth/registration/ is available to **all**
* all others authentication api will only return information about current login user
* /articles/ (**GET,POST**) and /articles/<pk::id>/ (**GET**) is available to all login user 
* /articles/<pk::id>/ (**PUT,PATCH,DELETE**) is available to the author of the article