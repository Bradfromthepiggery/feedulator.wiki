We've used [Gulp](http://gulpjs.com) to handle menial tasks like minifying HTML, CSS, and Javascript files, compressing images, and checking code for overall correctness. These things are important for maintaining a performant application, but tedious enough that we wouldn't want to do them ourselves.

If you've come from [[Getting Started]], npm should have installed Gulp in your system. Otherwise, [this guide](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md#getting-started) should get you going. 

All the build functionality included with this application is provided in ``./gulpfile.js``. The following command line options are available:

### ``gulp build-html``
Used to prepare HTML for deployment.

1. Lints and cleans extraneous whitespace from all HTML files.
2. Prettifies HTML - This does things like rearranging id/class/attribute ordering and fixing indentation.
3. Writes the results of #1-#2 to the original file.
4. Converts all ng-* attributes to data-ng-* attributes so that the HTML passes W3C validation.
5. Minifies the HTML. This is very important for AngularJS applications because some part of the application logic ends up inside the HTML itself, increasing the file size.
6. Writes the cumulative results of #3-#6 to a new file with ``.min`` appended to the end of the filename.

### ``gulp clean-html``
Used to delete HTML files which have already been built. This removes all HTML files with ``.min`` appended to the end of the filename.

### ``gulp build-css``
Used to prepare CSS for deployment. This concatenates all CSS files into a single file and writes it to the original directory. If one chooses to use a CSS pre-processor, this is where the pre-processing would be performed (before concatenation).

### ``gulp post-process-styles``
A follow-up action to ``gulp build-css``, this only needs to be run if we are interested in speed gains.

1. Compares the concatenated CSS file to all HTML files and removes any CSS selectors which are not referenced.
2. Checks colors and warns if any two colors are perceptually similar to each other - you should only choose one or the other, because humans can't differentiate between the two anyway. Doing so could potentially allow the minification functions to further decrease your code size.
3. Runs [AutoPrefixer](https://github.com/postcss/autoprefixer) to add browser and vendor prefixes to all css selectors where appropriate.
4. Runs [RECESS](http://twitter.github.io/recess/) to standardize tricky styles and keep things clean.
5. Write the current file to the current directory
6. Runs [CSSO](https://github.com/css/csso) to perform both normal and structural minification on the final file.
7. Write the current file to the current directory with a ``.min`` flag appended to the filename.
8. Runs [Bless](http://blesscss.com/) to provide some amount of support for legacy IE browsers. Mileage varies with this one simply because IE is unpredictable, but we are merely making a best-effort attempt to support anything below IE8.
9. Writes the current file to the ``/ie`` subdirectory for reference by IE browsers.

### ``gulp clean-css``
Used to delete CSS files which have already been built. This removes all CSS files with ``.min`` appended to the end of the filename.

### ``gulp build-scripts``
Used to prepare JavaScript files for deployment.

1. Runs [ng-annotate](https://github.com/olov/ng-annotate) to extract and re-process AngularJS injection parameters. This must be done before minification to prevent the minification utility from shortening injection variables and breaking everything.
2. Runs [JSHint](http://jshint.com/) with default settings to lint the code and warn if anything goes wrong.
3. Strips all debugging statements (``console.log``, ``console.error``, etc.) from the code so developer tantrums don't show up in the deployed version of the application.
4. Runs [Uglify](https://github.com/mishoo/UglifyJS2/) to minify all JS files.
5. Write files to their respective directories with ``.min`` appended to the end of the filename.

### ``gulp clean-scripts``
Used to delete JS files which have already been built. This removes all JS files with ``.min`` appended to the end of the filename.

### ``gulp build-docs``
Runs [ngdocs](https://www.npmjs.com/package/ngdocs) to parse the JSDoc syntax in JS files and generate the documentation. This is placed in the ``/docs`` folder.

### ``gulp clean-docs``
Used to delete documentation which has been built. This removes the ``/docs`` folder.

### ``gulp build-manifest``
Parses the file structure and creates a tree of assets, which is written to ``./app.manifest`` for caching by the browser. This provides some amount of offline functionality. For more information, see [here](https://developer.mozilla.org/en-US/Apps/Build/Manifest)

### ``gulp opt-images``
Optimizes images.

1. Runs [imagemin](https://www.npmjs.com/package/imagemin) on any images in the project. If it is a PNG image, compress it losslessly with interlacing using [PNGCrush](http://pngcrush.com/). If it is a JPG image, compress it with loss at 80% and set the file headers such that the asset loads progressively. If it is an SVG image, use [SVGO](https://github.com/svg/svgo) to strip unnecessary data from the file.
2. Write each file to its respective directory in place.
3. Generate a [webp](https://developers.google.com/speed/webp/?csw=1) version of the image for lazy-loading by browsers that support it, and put them in a common ``/webp`` folder.