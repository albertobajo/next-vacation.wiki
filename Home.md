It has been asked for an API that list given activities filtered by category, district and location; and it should be future-proof too, currently all the activities are from Madrid, but it may change in a future.

## Stack

I choose the stack I am used to work with (except PostGIS):
- [x] Rails 6 API-only (--api)
- [x] PostgreSQL + PostGIS
- [ ] Redis (I ran out of time)
- [x] Docker

Why using a database? There are currently few activities and only one city, _but think of it as the first milestone in a bigger project_.

Why Docker? To avoid problems with gem dependencies, versions, different PostgreSQL, ...

## E-R Diagram

![](https://i.imgur.com/aL5qKDO.jpg)