# RESTful API for LateX editor
This project runs on **Python3** and required the following libraries
* Djaogo 2.0+
* djangorestframework 3.9.0
* django-rest-auth 0.9.3
* django-cors-headers 2.4.0
## Document
### Authorization part
/rest-auth/login/ (**POST**)
* username
* email(optional)
* password  

Returns Token key  

/rest-auth/logout/ (**POST**)  

/rest-auth/password/reset/ (**POST**)  

* email  

/rest-auth/password/reset/confirm/ (**POST**)
* uid
* token
* new_password1
* new_password2  

/rest-auth/password/change/ (**POST**)
* new_password1
* new_password2
* old_password  

/rest-auth/user/ (**GET, PUT, PATCH**)
* username
* first_name
* last_name  

Returns pk, username, email, first_name, last_name 

/rest-auth/registration/ (**POST**)
* username
* password1
* password2
* email(optional)  

Return token 
### Editor part
/articles/(**GET**) 

Return exist artilces  
/articles/(**POST**)
* title
* detail  

/articles/<pk::id>/(**GET,PUT,PATCH,DELETE**)