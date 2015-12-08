# User
<p>User objects contains the username, which is used for login credentials.  Also a full name is contained in the user object as well as a hash password, which is the encrypted password that the user provided during registration. </p>
[< BACK](https://github.com/ethanln/curso/wiki)
 
<p>{</p>
	users : [
		{
			_id : string,
			name: string,
			username: string,
			passwordHash: string
		}
	]
<p>}</p>
 