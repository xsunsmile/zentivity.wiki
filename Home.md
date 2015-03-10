## Create Event

        var event = Event()
        event.title = "Soup Kitchen"
        event.descript = "Let's serve soup!"
        event.admin = PFUser.currentUser()
        event.startTime = NSDate()
        event.endTime = NSDate()
        
        // Photos Relationship

        // If you want to upload photos
        let image1 = UIImage(named: "activity1")
        let image2 = UIImage(named: "activity2")
        event.photos = Photo.photosFromImages([image1, image2])

        // If you do not want to upload photos
        event.photos = []

         // Set invitedUsernames to set invited relationship!
        event.invitedUsernames = ["awen@zendesk.com", "ehuang@zendesk.com", "hsun@zendesk.com"]
        
        event.createWithCompletion { (success, error) -> () in
            // code
        }

## Events

        let currentUser = currentUser as User
        
        // Supported types ["admin", "invitedUsers", "confirmedUsers", "declinedUsers"]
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