Welcome to the dFlow wiki!

## Local user management

### Concept
Local user credentials are stored in the file ```config/passwd```. There is a sample file provided with the precreated user ```admin``` and password ```admin```.

When the Rails application starts it populates its database with User objects from this local file, if they haven't been added already. Existing users are not added again.

Password verification is against the file, not the database (which does not hold any password information), and the password is created using ```BCrypt::Password.create("<very-secret-password>")```.

### Adding user or replacing their password
The script "add_user.rb" adds a user, or if the user already exists, it just changes the password.

    $ ./add_user.rb 
    Username: newuser
    Password: <very-secret-password>
    Full name: New User
    Email: new_user@example.com
    Role (ADMIN, OPERATOR): OPERATOR
    Restart Rails application to load new user
    $ 

When adding a new user, a Rails application restart is required.

### Removing a user
```TODO: Actual removal from database```

Edit file and remove line for user. They can no longer login.
