# Overview
Event Sync is only necessary if you are using Church Community Builder (CCB). The Event Sync utilizes the CCB API to transfer information about individual events and organizations into the Liquid Outreach Plugin.

![](https://github.com/LiquidChurch/lqd-outreach/blob/master/assets/help/events-sync-0-24-0.JPG)

# Walkthrough of Sync Process

## Setting a Fetch Date
The first thing we have to do is set a fetch date. The fetch date is given to the CCB API as a parameter which tells the CCB API which events/groups to return.

Any event or group which was created or updated on or after the fetch date will be pulled over to WordPress. You'll want to select a fetch date far enough back that any upcoming events will be included in the data the CCB API returns while at the same time not so far back that the CCB API sends over a lot of data for past events.

WHY?: Why don't we have a "fetch all events occurring after date" instead of fetching all events by their creation/update date? Simple, the CCB API only allows us to pull events by their creation/update date. You can submit a help desk ticket to CCB requesting that they expand their API. Unfortunately, unless they do so we cannot provide this functionality.

Once you have selected a fetch date click Save.

LO will begin fetching the appropriate events/orgs based on your fetch date and you will see a message that looks like this:
![](https://github.com/LiquidChurch/lqd-outreach/blob/master/assets/help/events-sync-fetching-0-24-0.JPG)

The fetching may take from a few seconds to a few minutes depending on how far back you set the fetch date and how many events/groups have been created/updated since that time. Once the fetch completes you will see a pop-up button that looks like this:

![](https://github.com/LiquidChurch/lqd-outreach/blob/master/assets/help/events-sync-fetch-complete-0-24-0.JPG)

Note that this fetching pulls the events/orgs into a temporary table. You cannot actually see these events/orgs within the LO user interface at this point, they need further processing.

# Configuring Fetch Data Sync Filter
Since CCB doesn't allow us to be very specific in which events/orgs it returns in response to our initial fetch request, there is a high likelihood that a number of the events/orgs in our temporary table are not ones we actually want to display using LO. This is why the data is first placed into a temporary table.

Now that we have the data in a temporary table in WP we can perform more advanced filtering which will let us find only the events/orgs we actually want to post.

Below the fetch events and groups from date section we have the sync type and fetched data sync filter. At this time we will not discuss the sync types and will leave it as the default of bulk.

Below this section we have the fetch data sync filter and this is where we will direct our attention now.

![](https://github.com/LiquidChurch/lqd-outreach/blob/master/assets/help/events-sync-fetch-data-filter-0-24-0.JPG)

The Fetch Data Sync Filter provides us with a number of ways to filter out unwanted events/orgs:

1. Select Group - We can select a specific group to which the events are attached and only that group and its associated events will be synced. For example, one might have a group "LOVE WEEK" which is the "parent" of all the LOVE WEEK events.
1. Select Group Type - Each group can be a member of a group type. One can select a specific group type to import - for example, outreach groups may be in their group type of "Outreach" - in which case we can ignore the other groups and only pull data from the "Outreach" group type.
1. Select Department - These might include, for example: Kids, High School, Support Groups, etc.
1. Filter by Start Date - Usually we will only want events that are going to occur in the future, not those that have already past.
1. Filter by End Date - Depending on how far out you schedule events in the future you may not want all events to appear in LO.

These filters can be operated together. In other words, one can choose to set a group type, start date, and end date and LO will only sync those events/groups which actually match those criteria.

Once we have set our filters (if any) we can choose to synchronize the data from the temporary table into the actual LO table by clicking on Sync All.