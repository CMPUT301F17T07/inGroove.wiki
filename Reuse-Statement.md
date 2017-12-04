The following libraries were used in the making of inGroove:


### jestDroid
  * Used to enable interfacing with ElasticSearch for searches and queries - [Source](https://github.com/searchbox-io/Jest/tree/master/jest-droid)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * No changes made to the jestDroid libraries.

### Google GSON
  * Enables simple conversion of model classes and objects to easily store them as JSON objects and as files/records - [Source](https://github.com/google/gson)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * No changes made to the GSON libraries

### Elastic Search
  * Framework for easy nosql record storage and retrieval over networks, used to enable user, habit, and habit event sharing and searching - [Source](https://www.elastic.co/products/elasticsearch)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * No changes made to the elastic search libraries

### Android Documentation Examples
  * Used to help understand the MVC model enabled by android activities. Enables real time responsive interfaces. - [Source](https://developer.android.com/index.html)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * Changes made as listed in the below classes

# FrontEnd

### Date Picker Fragment
  * A fragment that allows selection of a specific date of the month - [Source](https://stackoverflow.com/questions/11527051/get-date-from-datepicker-using-dialogfragment)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.
### MapsActivity and ViewHabitEventsActivity
  * Use of map and location code as provided by Android documentation examples  - [Source](https://github.com/googlesamples/android-play-location/tree/master/LocationUpdates)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * Statement of changes. Map display code was only used as a guideline for helping to create own code to display user maps. The code for obtaining location updates was largely unchanged. Only some variable declaration locations and names were altered to fit this project.
### FollowRequestAdaptor and FollowAdapter
  * Custom adapter for list population with custom object data - [Source](https://www.journaldev.com/10416/android-listview-with-custom-adapter-example-tutorial)
  * Content provider (JournalDev.com) required only attribution.
### HabitStatsActivity 
  * Use of joda time for week calculations - [Source](http://www.joda.org/joda-time/)
  * Available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html), compatible with the MIT licence.
  * No changes made to the joda time library

# Backend

### Queries
  * Bool queries used to match multiple properties of an object within the inGroove Elasticsearch index--eg. follow objects needed to have a specified follower, followee, and status - [Source](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html)
  * Wildcard queries were to used to match habit names/comments...etc. - [Source](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-wildcard-query.html)

### InGroove, Application Context
  * Method for accessing context within classes that are not descendants of activities - [Source](android-context-without-being-in-an-activity-and-other-activity-less-programmin)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.

### HabitEventManager, HabitManager
  * Method for conversion of JSON to a typed array list using GSON - [Source](gson-convert-from-json-to-a-typed-arraylistt)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.

### Saving to Disk
  * The process for saving and loading JSON data to hard disk storage was based upon the methods taught in Lab No. 3 -  [Source](https://github.com/joshua2ua/lonelyTwitter)
  * Code for loading from disk was also based heavily upon the Android documentation on BufferedInputReader -  [Source](https://developer.android.com/reference/java/io/BufferedReader.html)
  * Conversion of Bitmap objects to byte arrays for storage in local files and ElasticSearch (as strings) - [Source](https://stackoverflow.com/questions/13562429/how-many-ways-to-convert-bitmap-to-string-and-vice-versa)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.

### Mapping/Re-Mapping Index
  * The inGroove index mapping was based on the examples provided in the official ElasticSeach documentation - [Source](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)

### JestClient Configuration
  * The official Jest Droid documentation was used to configure the JestClient to execute queries, put, get requests with the Elasticsearch server - [Source](https://github.com/searchbox-io/Jest/tree/master/jest#usage)

### AsyncTask Extension
  * Custom subclasses of AsyncTask were built around the code developed in Lab No. 6 which was originally forked from Joshua2ua - [Source](https://github.com/joshua2ua/lonelyTwitter)
  * Our method for notifying classes upon background tasks completion was based on the code found here - [Source](https://stackoverflow.com/questions/12575068/how-to-get-the-result-of-onpostexecute-to-main-activity-because-asynctask-is-a) - The code is publicly available under the CC-BY-SA, compatible with the MIT license.

### Field Analyzers
  * UserIDs were mapped as "not_analyzed" fields, whereas Strings representing the names of comments or habit events or habits were mapped into a field that used Elasticsearch's standard analyzer - [Source](https://www.elastic.co/guide/en/elasticsearch/reference/current/analyzer.html)

### Offline/Online Data Syncrhonization
  * Device/Server data synchronization was built using the command design pattern - [Source](https://sourcemaking.com/design_patterns/command)