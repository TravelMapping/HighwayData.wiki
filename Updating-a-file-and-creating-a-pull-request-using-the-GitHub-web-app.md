_Note: images will be added later...alterations and clarifications are welcome :) -mapcat_

To edit a .wpt file using the GitHub web app, first navigate to the folder containing the file you wish to update.

From [TravelMapping](https://github.com/TravelMapping), select the HighwayData repository

From [HighwayData](https://github.com/TravelMapping/HighwayData), select the hwy_data folder

The [hwy_data folder](https://github.com/TravelMapping/HighwayData/tree/master/hwy_data) contains folders for each TM region. Select the region that includes the highway you wish to edit. If you generally only edit highways in one region, save the region's folder as a bookmark in your browser.

In the regional folder ([AB](https://github.com/TravelMapping/HighwayData/tree/master/hwy_data/AB) for example), you'll see all of the systems that have been developed in that region. Select the system that includes the highway you wish to edit (such as [canab](https://github.com/TravelMapping/HighwayData/tree/master/hwy_data/AB/canab)). Make sure that the drop-down menu above the list says **Branch:master**. Select a file from the list. The code will appear in a box. Directly above the box on the right is a pencil image. Click the pencil, and the code becomes editable.

If the edit is minor, such as changing the name of a waypoint, you will probably find it easiest to simply edit the relevant line of code in the web app. However, if you are moving waypoints or shaping points, or inserting new ones, it is much easier to use the [CHM waypoints editor](http://cmap.m-plex.com/tools/wpteditv3/wptedit.html).

_(link to "how to use the waypoints editor" will go here)_

Please note that if a waypoint is in use, you must maintain it as a deprecated label. Insert the new waypoint name on the line in front of it, and place a + directly ahead of the old name (no space).

_(link to "how to determine if a waypoint is in use" will go here)_

Once you're finished making changes to the file, it's time to create a pull request. Click the green **Propose file change** button below the edit box.

This will take you to the "Comparing changes" screen. Note the drop-down menus at the top: **base fork:**, **base:**, **head fork:**, and **compare:**. Leave **base fork:** and **base:** alone. **head fork:** should have your username after the colon. Clicking on **compare:** will list several recent head branches, many of which will be named patch-##. The default will have a check mark next to it, and if you are only planning on submitting one file in this pull request, use the default. Otherwise, select the head branch you're currently working on, and the file will be added to that pull request.

Below these drop-down menus, you will see two copies of the file you just edited side-by-side. On the left, the text you removed is highlighted in pink, and on the right, the text you added is in green.

If everything looks right, hit the green **Create pull request** button. Name the pull request (or use the default if it's not ambiguous) and, optionally, add a comment. Hit **Create pull request** again and the pull request will be added. If the administrator approves it, your edited file(s) will be merged with the master.

_(link to "when and how to add a line to the Updates list" will go here)_