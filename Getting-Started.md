Clone the project to a local directory or download it directly. To clone, run:
```shell
git clone https://github.com/kenlimmj/feedulator.git
```
Note that for this to work you must have Git installed on your system. Run npm and Bower (in that order) to install and update dependencies:
```shell
cd feedulator
npm install
bower install
```
These should proceed without issue. If you don't have npm, run:

```shell
curl https://www.npmjs.org/install.sh | sh
```

This downloads the installation files to your command line, unpacks them and loads them into your system exactly where they are needed. If you don't have Bower, run:

```shell
npm install bower
```
We use npm to install dependencies related to the build scripts used to prepare the application for deployment, and we use Bower to install third-party libraries used for application functionality. 

Sometimes new versions for the dependencies we use are released. If these dependencies conflict with each other, Bower will prompt you to make a choice of version in the command line. It's normally safe to choose the newest version (i.e. the one with the largest number), but if anything goes wrong, wipe and restart!

Next, start a local server. We recommend [http-server](https://www.npmjs.com/package/http-server), for which the instructions below are valid:
```shell
http-server .
```
Note that any other local server should work without issue. If you have Python installed on your computer and don't want to install anything else:
```shell
python -m SimpleHTTPServer .
```
Once you're up and running, navigate to ``http://localhost:8080`` in your browser. Note that because ``HTML5Mode`` is not enabled on this AngularJS instance, loading the project root will cause URL injection and your actual browsing address will become ``http://localhost:8080/#/``. You can read more about that [here](https://docs.angularjs.org/api/ng/provider/$locationProvider#!). We intentionally keep ``HTML5Mode`` off so that permalinks to the site do not require ``.htaccess`` rewrites. This minimizes the footprint of the application on the main server.