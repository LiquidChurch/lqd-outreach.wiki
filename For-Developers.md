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
