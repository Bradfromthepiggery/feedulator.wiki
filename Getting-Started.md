Clone the project to a local directory or download it directly. Run npm and Bower (in that order) to install and update dependencies:
```shell
npm install
bower install
```
Next, start a local server. We recommend [http-server](https://www.npmjs.com/package/http-server), for which the instructions below are valid:
```shell
http-server .
```
Note that any other local server should work without issue. Once you're up and running, navigate to ``http://localhost:8080``. Note that because ``HTML5Mode`` is not enabled on this AngularJS instance, loading the project root will cause URL injection and your actual browsing address will become ``http://localhost:8080/#/``. You can read more about that [here](https://docs.angularjs.org/api/ng/provider/$locationProvider#!). We intentionally keep ``HTML5Mode`` off so that permalinks to the site do not require ``.htaccess`` rewrites. This minimizes the footprint of the application on the main server.