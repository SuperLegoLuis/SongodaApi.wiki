ResourceOwners are owners of a resource. Duh. You can't create an object of this type, you must create either a User or a Team.

## Getting a ResourceOwner
You can get a ResourceOwner by getting the owner of a resource:
```java
resource.getOwner();
```
Or casting from a [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users) or Team:
```java
(ResourceOwner) user;
```

## Using ResourceOwners
### getId()
Returns the ID
### getSlug()
Returns the slug found in the URL(s)
### getCover()
Returns the URL of the cover image.
### getLocation()
Returns the specified location.
### getGithub()
Returns the provided GitHub URL.
### getTwitter()
Returns the provided Twitter URL.
### getWebsite()
Returns the provided website.
### getSupport()
Returns the support/contact details.
### getResources()
Returns a list of [Resources](https://github.com/SuperLegoLuis/SongodaApi/wiki/Resources) that the User/Team owns.
### getType()
Returns the type of ResourceOwner, this can return `TEAM` or [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users).