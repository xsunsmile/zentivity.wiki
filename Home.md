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
        event.startTime = NSDate()
        event.endTime = NSDate()

         // Set invitedUsernames to set invited relationship!
        event.invitedUsernames = ["awen", "ehuang", "hsun"]
        
        event.createWithCompletion { (success, error) -> () in
            // code
        }

## Events

        let currentUser = currentUser as User
        
        // Supported types ["admin", "invited", "confirmed", "declined"]
        let type = "admin" 
        
        currentUser.eventsWithCompletion(type) { (events, error) -> Void in
            if error == nil {
                let events = events as [Event]
                for event in events {
                    println(event)
                }
            }
        }

## Create Photo

        let image = UIImage(named: "test.png")

        event.addPhotoWithCompletion(image!, { (success, error) -> Void in
            // code
        })

## Create Comment

        let text = "This event sucked!"

        event.addCommentWithCompletion(text, { (success, error) -> Void in
            // code
        })

## Confirm Event

        currentUser.confirmEvent(event, { (success, error) -> Void in
            // code
        })

## Decline Event

        currentUser.declineEvent(event, { (success, error) -> Void in
            // code
        })