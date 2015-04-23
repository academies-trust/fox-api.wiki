# Introduction

This is a RESTful API, intending to be as simple, flexible and responsive as possible.

# REST Basics

In RESTful APIs, there are resources. Some example resources could be:
* Users
* Posts
* Events

Each of these resources can have a number of "methods", which are coupled closely together with a HTTP Request Type. Using **Events** as an example, the Request Types, a URL and Methods could be:

* **GET:** url.com/events - list the Events
* **POST:** url.com/events - create an Event
* **GET:** url.com/events/X - retrieve a single Event
* **PATCH:** url.com/events/X - update an Event
* **DELETE:** url.com/events/X - delete an Event

There are a few more Request Types and actions, but they are not applicable to this API.

# Related Data

I've built this API in such a way that related data can be embedded in a single request, to avoid multiple request where possible, which would be laborious for both you and the API. The embeddable data for each resource is visible on each individual Resource's Wiki Page.

## Including related Data
Sticking with our Events example, you might want to pull back the group that an Event is in relation to.

The request for this would look like:

    **GET:** url.com/events/X?include=group

The group for this event will then be "embedded" within the data response.

You can also chain these includes.

    **GET:** url.com/events/X?include=group.users

Would include the group, but also the users of the group (effectively showing you the audience for this Event). This chaining can be up to 5 levels deep.

You may also include multiple related datas, where possible.

    **GET:** url.com/events/X?include=group.users,comments

The above URL would return the group and the users of the event, as previously mentioned. However, the event would also include the comments relating to the event as another resource.

**Please check the wiki page for each resource to find out the possible included data for that resource.**

# Limiting and Pagination
I've also built in request limiting and pagination, in order to ensure that particularly large data-sets are still retrieved promptly, and don't cause server issues. It also makes client-side displaying of this data much more consistent.

## Limit
To alter the number of resources returned, your request can use a variable defined as **"number"**. There is an upper-limit set server-side for this, which may change depending on server load. This varies per resource, and will be published on each resource page.

    **GET:** url.com/events?number=25

The above request would limit the events displayed to 25

## Pagination or Offsetting
To make limiting effective, you will also need to use Pagination or Offsets.
This is very simple to do, using the **"cursor"** variable.

    **GET:** url.com/events?number=25&cursor=100

The above request will display the 25 events after the first 100.

## Pagination Meta
Each request will be returned with META as well as the standard DATA.
This will show the data size, as well as the total count, and current position of the **"cursor"**.
You can use this data to display a page number, or calculate whether the request is at the start or end of the resultset.

# Pagination on Embedded Data
The same theory can be applied to embedded resources, through a slightly different syntax

    **GET:** url.com/events?number=25&cursor=100&include=group.users(number=5|cursor=10)

The above query will return 25 events, ignoring the first 100.
Of these events, it will also show the applicable group of each event, and 5 of that group's users ignoring the first 10.

It's unlikely the above request would actually be made, but this should give you some idea of the flexibility of this API.