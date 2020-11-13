# simple version publish:

> 	## Describe
> 		while frontend do the "search"
> 		return all the works (only name,id, simple discribe, picture (option)) that contain such keyword, 

> 	## message input:
> 		keyword

> 	## message output:
> 		Works' name & id & simple discribe & (picture)

# Detail version publish:

> 	## Describe
> 		while frontend click item on simple version
> 		return all the detail(inkl. comments) about that work, as well as the private comment which link to the user name(null while null)

> 	## message input:
> 		Works' name & id, User Name

> 	## message output:
> 		Works(Detail,Comment(public/private))

# send one Comment:

> 	## Describe
> 		while click send button on the comment editor(frontend should control that is not empty)
> 		save item into the database

> 	## message input:
> 		Works' name, Comment Detail, User Name

> 	## message output:
> 		0,1

# public one Comment:

> 	## Decribe
> 		while click public button on one comment(frontend should control what the user is an admin)
> 		save change item into a public one(database), return a certain number of it

> 	## message input:
> 		Comment Detail,Comment Owner

> 	## message output:
> 		Comment ID

# delete one Comment:

>       ## Describe:
> 		while click delete buuton on one comment 
> 		delete item in the database 

> 	## message input:
> 		Comment Detail,Comment Owner

> 	## message output:
> 		0,1