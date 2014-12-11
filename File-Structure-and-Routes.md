## File Structure

An abbreviated view of the application file structure is as follows:
```
├── app
│   ├── app.js
│   ├── animal
│   ├── assets
│   ├── common
│   ├── component
│   └── feed
├── theme
├── bower_components
├── data
│   ├── authorizedUsers.json
│   └── nutrientMasterList.json
├── index.html
├── log
├── bower.json
├── package.json
├── feedulator_server_v_1.jar
├── clean_history.sh
├── start_server.sh
├── stop_server.sh
├── restart_server.sh
├── browserconfig.xml
└── apiary.apib
```
- ``app`` contains application specific files. ``app.js`` specifies Angular's global dependencies and defines the main Angular application. ``animal``, ``feed`` and ``component`` contain view templates and controllers for their eponymous features. ``common`` contains view templates and controllers for shared functionality like the home page, filters, and API hooks. ``assets`` contains image assets used throughout the site.
- ``theme`` contains theme assets and CSS.
- ``bower_components`` contains third-party libraries, and is managed by Bower.
- ``data`` contains flat-file JSON data used when the application is initialized. ``authorizedUsers.json`` stores the email addresses of privileged site users. ``nutrientMasterList.json`` stores a list of nutrients which are used when creating components and animals.
- ``index.html`` is the main entry point for the application.
- ``log`` stores server log files.
- ``bower.json`` and ``package.json`` are used by Bower and npm respectively for constraint resolution when updating packages and dependencies.
- ``feedulator_server_v_1.jar`` is the API engine. It interacts with the SQL database and operates as a long-lived daemonic process on the server. The scripts ``{start,stop,restart}_server.sh`` and ``clean_history.sh`` perform their eponymous functions.
- ``browserconfig.xml`` specifies icon properties for Windows 8 Tiles
- ``apiary.apib`` stores the API documentation, and is updated automatically from [Apiary](http://apiary.io)

## Routes

The application implements the following routes:

- `/`: Maps to ``home``
- `/feeds/all`: Maps to ``feed-list``, and shows all feeds
- `/feeds/{id}`: Maps to ``feed-view``, and shows the feed identified by {id}
- `/feeds/{id}/edit`: Maps to ``feed-edit``, and allows for editing of the feed identified by {id}
- `/components/all`: Maps to ``component-list``, and shows all components
- `/components/{id}/edit`: Maps to ``component-edit``, and allows for editing of the component identified by {id}
- `/animals/all`: Maps to ``animal-list``, and shows all animals
- `/animals/{id}/edit`: Maps to ``animal-edit``, and allows for editing of the animal identified by {id}

All other routes are considered invalid, and map to ``404``
