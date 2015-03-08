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

         // Set invitedUsernames to set invited relationship!
        event.invitedUsernames = ["awen", "ehuang", "hsun"]
        
        event.saveWithCompletion { (success, error) -> () in
            // code
        }

## Hosted Events

            let currentUser = PFUser.currentUser() as User
            currentUser.hostedEventsWithCompletion { (events: [Event], error: NSError!) -> Void in
                if error == nil {
                    // code
                }
            }