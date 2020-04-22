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

## Using Resources
### getId()
Returns the ID of the resource. (Example: `143`)
### getOwner()
Returns a `ResourceOwner`, the owner of the resource.
### getName()
Returns the name of the resource, this is the title found on the product page. (Example: `Admin GUI Premium`)
### getSlug()
Returns the slug, which is found in the URL of the product page. (Example: `admin-gui-premium`)
### getDownloads()
Returns the total number of downloads the resource has had.
### getPrice()
Returns the price of the resource, returns 0 if it's free.
### getViews()
Returns the number of views the resource's page has had.
### getBanner()
Returns the URL of the resource's banner.
### getBodyBBCode()
Returns the BBCode of the plugin's main text area.
### getBodyHTML()
Returns the HTML of the plugin's main text area.
### getCurrency()
Returns the currency that the resource uses for payments (Example: `GBP`)
### getDescription()
Returns the description of the resource.
### getIcon()
Returns the URL of the resource's icon.
### getTagline()
Returns the tagline of the resource. (Example: `Amazing custom enchants with a tier system!`)
### getRating()
Returns a `String` containing the rating out of 5 stars.
### getReviews()
Returns the number of reviews the resource has.
### getCreatedAt()
Returns a `long` stating when the resource was created.
### getUpdatedAt()
Returns a `long` stating when the resource was last updated.
### getStatus()
Returns a `ResourceStatus`, this can be `APPROVED`, `PENDING` or `DECLINED`.
### getUrl()
Returns the URL of the resource's page.
### getType()
Returns the type of the resource. (Example: `ResourceType.PLUGIN`)
### getJars()
Returns a list of [jars](https://github.com/SuperLegoLuis/SongodaApi/wiki/Jars-(Files)). `getJars().get(0)` returns the lastest file.
### getReviewsList()
Returns a list of `Review`s.
### getPayments(String apiKey)
Returns a list of payments that apply to the resource.