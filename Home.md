Since this project mostly needs frontend development right now, here is a quick outline of what your frontend needs to do (ideally in a wizard-style interface):

* Page 1: welcome the user, 'share the bern', tell them that there's all kinds of Bernie stuff going on and that they can help promote it with a flyer! Click to move to next page.
* Page 2: present an event search interface. Let user select search parameters similar to the campaign page's advanced search. Perform search and move on to page 3.
* Page 3: display 2 columns. Left is event search results, right is events that the user wants on their flyer. Drag and drop between these columns. Also allow reordering of events using drag and drop. Click next to move on and confirm selection/order of events.
* Page 4: display available flyer templates and let the user select one (I'm thinking 3-column grid).
* Page 5: display available layouts using the previously selected template (my preference would be a list with thumbnails on the left and explanatory text on the right).

Page 5 has a big 'build' button that is enabled after user has selected their layout. This button actually builds and downloads the flyer PDF. (Or maybe move that to a new Page 6).

The backend server offers the following functions to help you do that:

## Display available flyer templates and layouts:

### /available
Returns a JSON object listing available PDF templates (backgrounds) for flyers, and layouts that can be applied to the user's events.

### /preview/{templatename}/{layoutname}/preview.jpg
Generates a small preview image of a complete flyer produced using the given template and layout. If you just want to preview a template, `preview/<templatename>/preview.jpg` will preview the template by applying a default layout. Previews take a moment to generate, but the preview thumbnails are then cached. The official version at http://flyers.forbernie.com pregenerates all the previews on deployment using the `pregen_previews.py` script.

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

This call may take a second and will return a json object that contains a `download` key after it has completed the PDF.

### /download/{downloadkey}

Actually downloads the flyer PDF that was previously built (as an attachment, so you can initiate the download using `window.location.href` but still stay on the same page). The download expires on the server after it's complete, so this call cannot be performed more than once per key.

**Note:** The built flyer is always one page. Extra events that overfill the first page will be dropped.