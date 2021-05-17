## Security
We added the "Auto Sign Out" feature for our product because many users don't really think about privacy and tend to forget to sign out of the product after they are done using it. So, we took the step to make sure our users are safe from any cyber issues. 

## Implementation
We are using firebase for our authentication but firebase unfortunately don't have a function which you can call to sign out a user after certain period of time. So, we wrote a small function which signs out a user after 30 minutes of being signed in. To calculate the minutes, we do `currentTime - user.auth_time` and once the 30 minutes mark hits, we auto sign out the user and redirect them to the sign in page.