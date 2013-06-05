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
### System Information
This API part uses a different base URL:

`http://{CORE_IP}/yamj3/system/`

Using `system` on its own will respond with a simple string indicating that YAMJ is running, e.g.
> YAMJ v3 is running, uptime 02m13.107s

More comprehensive information can be returned using `system/info`
> {
>    "projectName":"Yet Another Movie Jukebox",
>    "projectVersion":"3.0-SNAPSHOT",
>    "moduleName":"YAMJ3 Core",
>    "moduleDescription":"Core of YAMJ project",
>    "buildRevision":"UNKNOWN",
>    "processorCores":4,
>    "javaVersion":"1.7.0_21",
>    "osArch":"amd64",
>    "osName":"Windows 7",
>    "osVersion":"6.1",
>    "startUpTime":"2013-06-05 14:34:54",
>    "buildDate":"2013-06-05 14:14:24",
>    "uptime":"31.969s"
> }


As with the other methods, adding `.json?callback=myFunctiontion` will wrap the returned JSON information for you.

***

### Examples
To get the video with id `1` in JSON format

`http://localhost:8888/yamj3/api/video/1`

And the same video with a JSONP function called "myFunction"

`http://localhost:8888/yamj3/api/video/1.json?callback=myFunctiontion`