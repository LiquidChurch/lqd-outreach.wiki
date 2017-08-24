# Release Notes
This section will provide day/time identified changes to this document and significant changes to the LOP plugin. To see if anything has been added since the last time you viewed the document, check here to see when the last update was made.
- 8/24/17 10:05 AM - Initial Testing Release - The document and test.liquidchurch.com have been released for a first wave of testing. Expect many updates to come.

# Overview
Thank you for being willing to help us test the Liquid Outreach Plugin (LOP). This plugin is under active development and we are currently focusing our testing on ensuring that LOP fully supports LOVE WEEK.

In this document we will discuss how LOP works, what needs testing, and how to report issues as you find them.

# Sign Up for GitHub
We keep track of issues using [GitHub's Issues](https://github.com/LiquidChurch/lqd-outreach/issues). If you look towards the top of this page you will see a menu tab Issues. Open this tab to view a list of the existing issues, to add comments, and to report issues you discover. Please take a few moments to review the existing issues to ensure that what you have found hasn't already been reported. Keeping the list of issues succinct is a big help!

# How to Report an Issue
You can help us resolve issues more quickly by providing us with detailed reports on the issues you encounter. For example, this message is not particularly helpful:

> I couldn't register.

Instead, one could write a message like this:

> I went to: https://test.liquidchurch.com/outreach/events/craft-and-song-with-seniors/ and entered my information into the Love Week Registration Form. It gave me an error message stating that "The event was full" even though under Additional Information it said that 1 space was still available.

We don't want to bog you down with telling us unnecessary details, but if you think it would be helpful, more information is always appreciated. For example, you might tell us in addition to the above:

> I tried registering on my Apple iPhone and then on a Chromebook. I received the same error from both devices when I attempted to register even though Openings is still showing 1!

# Where Do I Go To Test?
Right now we have a test server setup at https://test.liquidchurch.com/. To access LOP you'll need to go to this page specifically: https://test.liquidchurch.com/projects

By early next week we plan to be doing tests on the live server, but it is best if we can work out at least the majority of bugs on the test server.

# What Should Work?
1. Going to https://test.liquidchurch.com/projects should show a menu with the options Projects, Project Categories, Projects by City, Projects by Campus, and Days of the Week. You should be able to click on Projects or any of the drop-down menu items and have it take you to a listing of events filtered by the selection you have made. For example, if you click on Projects by Campus --> Morris County you should see a list of all the outreach events for LOVE WEEK being hosted by the Morris County campus.
1. On the list view page you should be able to sort the results by Project Title or Location. You should also be able to click on an individual project and be taken to its details page.
1. On the details page for a Project you should be able to see the title of the event, a brief description of the event, possibly an image that represents the event, the day/time of the event, how many openings remain, and the team leader's name and contact info. If there are available spaces you should also be able to (a) login to your CCB account and have your registration info. auto-populated or (b) sign up without a CCB account by entering your information manually.
1. Once you have registered for an event the number of openings should decrease on the page immediately. If there are no openings remaining the registration button/form should disappear.

# What Issues Do We Know About?
Please check the Issues tab to get the latest information on the issues we are already aware of it, but here are a few noticeable ones:
1. On the List View one cannot sort by Date, Category, Day, or Openings.
1. On the Event Details View one may have to click the - button next to CCB login to see the login form for CCB.
1. Categories are not populated on either the List View or the Detail View.
1. When one opens test.liquidchurch.com/projects/ there is only one project category (LOVE WEEK) and it has no image.
1. There is a blank menu bar on some pages (this is for displaying categories).
1. The Projects by Campus items don't fit well within their navigation menu.
1. The menu options (e.g. viewing Projects by Campus) disappear on a number of pages.
1. Leaders cannot yet see or register members of their group for an event.
1. Family members cannot yet see or register other family members for an event.
1. The permalink (e.g., https://test.liquidchurch.com/projects/ is not consistent, e.g., it might change to something like https://test.liquidchurch.com/outreach/categories/love-week/)

# What Else Will We Be Testing On?
There is a lot more to be tested, in addition to the items listed above and the items on the Issues page mentioned earlier there is a lot to the back-end. We will be looking for folks to help us with testing and implementing the back-end in the near future. This would include:
1. Adding categories to events.
1. Adding images to events.

This page will be a living document that will continue to be updated as time passes, so please check it regularly.