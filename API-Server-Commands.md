The API server has been configured to take care of itself. In most cases you shouldn't need to care about it. Sometimes, however, the API server does not respond because the server host shuts down the server hardware for maintenance or upgrades. Think of the API server as a program that runs on a computer - you only need to restart it when your computer starts up, but you don't need to think about it after that. 

A good way to test if the server is functioning correctly is to perform a cURL request to the server. From any terminal, run this:

```shell
curl http://thepiggery.net:8011/feedulator/
```

This should return a list of API endpoints and affordances. At time of writing, it should look like this:

```json
{
  "animal_all_url": "http://thepiggery.net:8011/feedulator/animal/all",
  "animal_one_url": "http://thepiggery.net:8011/feedulator/animal/{animal's name}",
  "component_all_url": "http://thepiggery.net:8011/feedulator/component/all",
  "component_one_url": "http://thepiggery.net:8011/feedulator/component/{component's name}",
  "mixture_all_url": "http://thepiggery.net:8011/feedulator/mixture/all",
  "mixture_one_url": "http://thepiggery.net:8011/feedulator/mixture/{mixture's name}"
}
```

If the server isn't responding, you'll see an eponymous message on the command line, which means you need to move on to the steps below.

### Server Commands

To start the server, run the following command:

```shell
sh /public_html/feedulator/start_server.sh
```

Similarly, to stop the server, run:

```shell
sh /public_html/feedulator/stop_server.sh
```

The server writes a quick and dirty record of requests received to ``/log/history.out``. You can use that for debugging purposes - feel free to delete it if it gets too big.

You can also perform a restart of the server. This does three things, it uses ``stop_server.sh`` to stop the server, cleans out the logs, then uses ``start_server.sh`` to get everything going again. This is useful when you've made some changes to the server and want to make the changes live. Note that the server will take a non-negligible amount of time to start up because it has to construct the cache. Give it a while, and don't smash your screen if you see a spinning circle.