Groups of [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users), these can contain more than a list of them though.

## Getting a Team
You can get a team from its slug:
```java
Team.fromSlug("slug");
```
Also, you can get a team by its ID:
```java
Team.fromId(1);
```

## Using Teams
### getOwner()
Returns the [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users) that created the team.
### getLogo()
Returns the URL of the team's logo.
### getFullLogo()
Returns the URL of the team's logo, in full?
### getDescription()
Returns the description of the group.
### getDiscord()
Returns the provided Discord Server invite.
### getMembers()
Returns a list of [Users](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users) that are part of the team.
### getResources()
Returns a list of [Resources](https://github.com/SuperLegoLuis/SongodaApi/wiki/Resources) that the team own.