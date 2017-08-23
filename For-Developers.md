# Overview
In this article I will attempt to hit on a few topics of interest to developers looking to edit the code for Liquid Outreach.

# Where is the CCB API Documentation?
There are a few places the CCB API documentation can be accessed, I recommend going straight to the documents hosted on AWS: [https://designccb.s3.amazonaws.com/helpdesk/files/official_docs/api.html](https://designccb.s3.amazonaws.com/helpdesk/files/official_docs/api.html)

# How is Data Synced to the Application
## From CCB API to WP Temporary Tables
The CCB API provides XML responses which are converted into JSON arrays. This data is then saved in two database tables that exist outside of WordPress' built-in tables:
1. wp_lo_ccb_events_api_data
1. wp_lo_ccb_groups_api_data

This is only a temporary holding place for the events and groups data. We created this temporary holding place because of limitations in CCB's API which make it impossibly to select with any significant precision which events one desires to bring over. The temporary table allows us to perform additional filtering on the events so that we only import into WordPress' tables those posts we actually want.

## From WP Temporary Tables to WP Posts and Post Meta Tables
When we perform a Sync, the specified records (based on the filters we set) are moved into two WordPress built-in tables:
1. wp_posts
1. wp_postmeta
Once they have been imported into wp_posts and wp_postmeta one still needs to publish the posts that have been created before the events/groups will show on the front-end. By default all posts/orgs are created with a status of Draft, this allows one to further refine which events/orgs are published and to edit the posts and the associated meta data.

# What CCB API Services Are Utilized By the Liquid Outreach Plugin?
Searching for these in the above referenced CCB API documentation is one of the easiest ways to find the relevant documents. Unfortunately, the CCB API docs are one big file without a hyperlinked Table of Contents, making navigating the API docs difficult.
1. Attendance Profile (attendance_profile) - Returns attendance info. regarding a specific occurrence of an event.
1. Attendance Profiles (attendance_profiles) - Returns attendance info. regarding events that occurred within a date range.
1. Event Profile (event_profile) - Returns the profile for a specific event identified by ID.
1. Event Profiles (event_profiles) - Returns all profiles that have been created or modified since a specified date.
1. Group Profile From ID (group_profile_from_id) - Returns a group profile for a specified ID. NOTE: Images have to be cached on the WP side as the URLs provided by CCB expire.
1. Individual Profile From ID (individual_profile_from_id) - Returns an individual's profile for a provided ID.

# CCB doesn't have the concept of Partner Organizations, how are you making Partner Organizations?
For our purposes the Group that created the Event is considered a Partner Organization. In order to make this work you should have Groups for each Partner Organization and have the events related to that Partner Organization created by the Group you created to represent the Partner Organization.