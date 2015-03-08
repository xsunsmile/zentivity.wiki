## Signup


        var user = User()
        user.username = "Ehuang"
        user.password = "123456"
        
        user.signUpInBackgroundWithBlock { (success, error) -> Void in
            // code
        }

## Login

        PFUser.logInWithUsernameInBackground(username: username, password: password) { (user, error) -> Void in
            // code
        }

## Create Event

        var event = Event()
        event.title = "Soup Kitchen"
        event.descript = "Let's serve soup!"
        event.admin = PFUser.currentUser()
        event.invitedUsernames = ["awen", "ehuang", "hsun"] // Use this to set the invited relationship!
        
        event.saveWithCompletion { (success, error) -> () in
            // code
        }