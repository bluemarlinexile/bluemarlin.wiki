Search File

There are currently two variables in the Search File:

1. $DEFAULT_LEAGUE - this will be replaced by config/bluemarlin.properties - league.default
1. You can opt not to use this, and replace it with the actual league name instead
1. $renderer - this will let you specify which renderer will be used, if not set, config/bluemarlin.properties - renderer.default will be used instead
1. The idea here is to be able to use a renderer that is tailored to the search. You might wanna show line graphs for an aggregate search for example.
1. You can also use renderer from the net, try hosting one on github pages, github gist
1. $TWENTY_MINS_AGO_IN_MILLISEC - this the time value 20 mins ago in milliseconds. You can use this for fields that are millisec valued like "shop.modified". See also this [blog post](exiletools.com/blog/2015/08/25/tutorial-creating-a-simple-item-availability-notification-script-with-python/) from exiletools.com

Here are some things that would help with understanding the Search Files:

* JSON: http://www.json.org/
* Blackmarket: Has an Advance Mode that can translate search from it's Search Form to JSON - https://www.pathofexile.com/forum/view-thread/1454058
* Exile Tools Shop Indexer: http://api.exiletools.com/info/indexer.html
* Exile Tools Elastic Mappings: https://github.com/thirdy/durian/blob/v0.2/durian/src/main/resources/net/thirdy/durian/backend/poe.json
* Elastic Search Doc on Query DSL: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html 