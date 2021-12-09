# MetaHub

## Routes 
### ***Users***
`/users`
-	**POST**
	-	create a new `user`
	
`/users/:id`
-	**GET**
	-	`User` profile
		- *If* the the `user` ***is*** logged-in	retrieve account information.
			- *If* the `user` is ***not*** logged-in display modal to sign-in or register.   
-	**PATCH**
	-	`Users` are allowed to edit their profile information.

- **DELETE** 
	- Allows *a* `user` to delete their profile.
		- *Potentially deactivation as well*
                - *Deletion does not remove a `request` or a `like`.*

`/users/:id/requests`
- **GET**
	-	Will allow `users` to see all of their published requests
		-	Landing page will have filters & pagination.

`/users/:id/likes`
-	**GET** 
	-	Will allow `users` to see all of their liked posts/ideas.
		-	Landing page will be the same as `/requests` 

`/users/:id/likes/:id`
- **DELETE**
	- Will allow `users` to remove their like.
		- Again will be something relatively simple like thumb down or +1
			- **Likes** can not go below zero.
### ***Requests***
`/requests`
-	**GET** 
	-	Will retrieve all requests in the database.
		-	Will implement pagination 
		-	Will implement filtering `Not sure at this time how`.
- **POST**
	- Will create a new request in the database.
		- Modal form?

`/requests/:id`
-	**GET**
	-	Get a single request based on its id 

`/requests/:id/likes`
- **POST** 
	- Will allow `users` to *like* a request
		- frontend will be something simple like a thumb up or +1.
		- 
- **PATCH**
	- Allowing editing ?*
	### ** No deletion 

