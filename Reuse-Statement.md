The following libraries were used in the making of inGroove:

* [jestDroid](https://github.com/searchbox-io/Jest/tree/master/jest-droid) - [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0)
* [Google Gson](https://github.com/google/gson) - [Apache 2.0 License](https://github.com/google/gson/blob/master/LICENSE)
* Elastic Search Licence: Apache License 2.0
* [Snippets from the Android Documentation](https://developer.android.com/index.html)
* [Joda-time](https://github.com/JodaOrg/joda-time) - [Apache 2.0 License](https://github.com/JodaOrg/joda-time/blob/master/LICENSE.txt)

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
  * Brief description - [YOUR SOURCE LINK]()
### InGroove
  * Method for accessing context within classes that are not descendants of activities - [Source](android-context-without-being-in-an-activity-and-other-activity-less-programmin)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.
### HabitEventManager, HabitManager
  * Method for conversion of JSON to a typed array list using GSON - [Source](gson-convert-from-json-to-a-typed-arraylistt)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.
### Saving to Disk
  * Conversion of Bitmap objects to byte arrays for storage in local files and ElasticSearch (as strings) - [Source](https://stackoverflow.com/questions/13562429/how-many-ways-to-convert-bitmap-to-string-and-vice-versa)
  * Code made publicly available under the CC-BY-SA, compatible with the MIT license.
### Converting JSON to POJO
  * Brief description - [YOUR SOURCE LINK]()