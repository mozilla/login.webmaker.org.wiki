## Webmaker User Data Model

```javascript
_id: {
    type: String,
    required: true
},
email: {   
    type: String,
    required: true,
    unique: true
},
username: {
    type: String,
    required: true,
    unique: true,
    validate: { // alphanumeric + "_-" + 20 char max }
},
fullName: {
    type: String,
    required: false,
    unique: false
},
createdAt: {
    type: Date,
    required: true,
    default: Date.now
},
updatedAt: { 
    type: Date,
    required: true,
    default: Date.now
},
deletedAt: { 
    type: Date,
    required: false,
},    
isAdmin: {
    type: Boolean,
    default: false
},
isSuspended: {
    type: Boolean,
    default: false
},
sendNotifications: {  << as in, email
    type: Boolean,
    default: true
},
sendEngagements: { << as in, email
    type: Boolean,
    default: true
}
```

## Login RESTful APIs

1. POST /user

        Purpose:

            Create a new Webmaker profile.
    
        Call Parameters:
            n/a
    
        Expected info:
            Minimum:
            
            {
                email: STRING | Persona email,
                username: STRING
            }
            
            Maximum: 
             {
                email: STRING | Persona email,
                username: STRING,
                fullName: STRING,
                isAdmin: BOOL,
                isSuspended: BOOL
            }
                
    
        Return:
            {
                 error: STRING,
                 user: Webmaker User Object (see schema at top of page)   
            }

        Security:
            Requires basicauth shared secret
                        
2. PUT /user/:id

        Purpose:

            Update a Webmaker profile
    
        Call Parameters:
           :id - the "_id" parameter of the Webmaker User model (see schema at top of page)
    
        Expected info:
            
            A copy of the webmaker user model object for the current user
    
        Return:
            {
                 err: STRING,
                 user: Webmaker User Object (see schema at top of page)   
            }

        Security:
            Requires basicauth shared secret
                        
3. GET /user/:id

        Purpose:

            Return a copy of the user's Webmaker User model object.
    
        Call Parameters:
           :id - the "_id" parameter of the Webmaker User model (see schema at top of page)
    
        Expected info:
            
            N/A
    
        Return:
            {
                 err: STRING,
                 user: Webmaker User Object (see schema at top of page)   
            }

        Security:
            Requires basicauth shared secret
            
4. DELETE /user/:id 

        Purpose:

            Delete a User from the Webmaker database
    
        Call Parameters:
           :id - the "_id" parameter of the Webmaker User model (see schema at top of page)
    
        Expected info:
            
            N/A
    
        Return:
            {
                 err: STRING
            }

        Security:
            Requires basicauth shared secret
                        
