## Information on the API in use by YAMJ

A basic API has been implemented using JSON.

This is the first pass of an API and therefore is subject to change and update as necessary as the data model changes.

Currently the API reflects the underlying model as used in the core, so there are things in there that are probably not needed and others that are missing.

***

The API can be called using the following base URL

`http://{CORE_IP}/yamj3/api/`

`CORE_IP` is the address of where your jetty install is running, usually you can use `localhost`.

You then append the following to that URL and replace `{id}` with the internal (database) ID of the object you want.

## JSON & JSONP
If you require JSONP formatted data, you can call the URL and append the following:

`.json?callback={function}`

***

### Video
`video/{id}`

`video/series/{id}`

`video/season/{id}`

### Artwork
`artwork/{id}`

### Person
`person/{id}`

### Other
`genre/{id}`

`certificate/{id}`

`studio/{id}`

***

### Examples
To get the video with id `1` in JSON format

`http://localhost:8888/yamj3/api/video/1`

And the same video with a JSONP function called "myFunction"

`http://localhost:8888/yamj3/api/video/1.json?callback=myFunction`tion`