These are files that the creator of a resource can upload. Changelog and statistics can be taken from this.

## Getting a Jar
To get a jar you need to get a resource, mentioned in [Resources](https://github.com/SuperLegoLuis/SongodaApi/wiki/Resources). To get the latest jar, do:
```java
resource.getVersions().get(0);
```

## Using Jars
### getId()
Returns the ID of the jar.
### getStatus()
Returns the status of the jar, can be `STABLE`, `ALPHA` or `BETA`.
### getVersion()
Returns the version of the jar.
### getSize()
Returns the size of the jar. (Example: `47KB`)
### getCreatedAt()
Returns a `long` stating when the jar was first uploaded.
### getUploadedBy()
Returns the [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users) that uploaded the jar.
### getMinecraftVersions()
Returns a list of working Minecraft versions.
### getUrl()
Returns the URL of the update.
### getDownloads()
Returns the number of downloads the jar has had.
### getDownload()
Returns the URL to download the file.
### getChangelogPlain()
Returns the changelog without any formatting.
### getChangelogBBCode()
Returns the changelog including BBCode formatting.
### getChangelogHTML()
Returns the changelog including HTML formatting.