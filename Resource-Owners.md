ResourceOwners are owners of a resource. Duh. You can't create an object of this type, you must create either a User or a Team.

## Getting a ResourceOwner
You can get a ResourceOwner by getting the owner of a resource:
```java
resource.getOwner();
```
Or casting from a User or Team:
```java
(ResourceOwner) user;
```