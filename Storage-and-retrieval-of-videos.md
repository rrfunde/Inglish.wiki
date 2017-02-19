## Getting Data from local Database Server and display in tableView.

For better user experience we are going to store video data locally(Core Data). So the typical Data display flow will be as shown below.
* On app start, Spawn thread for initialising core data.
* After finishing initialisation fetch `<=20` videos data.
* Initialise tableView
* On video delete if `count < 5` then call server API for new videos.
* When user scroll down then auto fetch further rows