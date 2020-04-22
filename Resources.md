# Resources
These are products that creators can post. Information like price, images and links can be gotten.

## Getting a Resource
To get a resource from its slug (found in the url) you can do:
```java
Resource.fromSlug("slug");
```
To get all of your resources, you can use: (Your API Key can be found in your account settings)
```java
Resource.myResources("apiKey");
```
To get all resources with a search term, you can use: (Currently Broken)
```java
Resource.fromName("Search Term");
```