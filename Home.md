Since this project mostly needs frontend development right now, here is a quick outline of what your frontend needs to do:

## Display available flyer templates and layouts:

### /available
Returns a JSON object listing available PDF templates (backgrounds) for flyers, and layouts that can be applied to the user's events.

### /preview/{templatename}/{layoutname}/preview.png
Generates a small preview image of a complete flyer produced using the given template and layout. If you just want to preview a template, `preview/<templatename>/preview.png` will preview the template by applying a default layout. Previews take a moment to generate, but the preview thumbnails are then cached.

## Let user select events:

### /events
This is a proxy back to Bernie's own campaign page [event search](https://secure.berniesanders.com/page/event/search_simple) (it doesn't support CORS, so your frontend has to use the proxy. Just use it like you would use Bernie's event search, i.e. instead of

```
https://go.berniesanders.com/page/event/search_results?orderby=zip_radius&zip_radius[0]=98101&zip_radius[1]=100&country=US&radius_unit=mi&format=json
```

use the local

```
/events?country=US&orderby=zip_radius&zip_radius[0]=98010&zip_radius[1]=100&radius_unit=mi&format=json
```

To figure out which queries you need for JSON data, just perform an advanced search on Bernie's page, then append `&format=json` to the results url.

## Building Flyers

### /build (POST request)
To actually build a flyer, POST to build with a JSON body. The body should contain:

* `template`: Name/ID of the template you want to use.
* `layout`: Name/ID of the layout you want to use.
* `events`: an array of event objects you want built into the flyer (copied over from Bernie's event search).

This call will return a json object that contains a `download` key.

### /download/{downloadkey}

Actually downloads the flyer PDF that was previously built (as an attachment, so you can initiate the download using window.location.href but still stay on the same page). The download expires on the server after it's complete, so this call cannot be performed more than once.