These are people who use the site, they may have resources or might just be browsing/buying.

## Getting a User
You can get a list of users by a search term using:
```java
User.fromName("Brianna");
```
You can get a user from their slug (Found in user's profile URL) using:
```java
User.fromSlug("brianna");
```
You can get a user from their ID using:
```java
User.fromId(1);
```

## Using Users
### getName()
Returns the name of the User.
### isVerified()
Returns `true` if they are a verified developer.
### getAvatar()
Returns the URL of the user's avatar.
### getBio()
Returns the bio of the user.
### getContact()
Returns the contact details of the user.
### getDiscordUsername()
Returns the user's Discord username.
### isDiscordVerified()
Returns true if the user is verified on the Songoda Discord Server.
### hasSongodaPlus()
Returns true if the user has Songoda Plus.
### getPosts()
Returns a list of Posts that other users have posted on this user's profile.

### More Methods
More methods have been inherited from [ResourceOwner](https://github.com/SuperLegoLuis/SongodaApi/wiki/Resource-Owners).