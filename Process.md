
[← Back to home](README.md)

## Background/Process

The data presented is from Wikipedia, NYC Open Data, and growersground.com.

While there are a number of maps plotting the vast amount of community gardens in the city, they all vary in number due to a lack of updates. The Open Data amount was the most up to date, but primarily focused on NYC GreenThumb gardens, excluding gardens and farms operated by other organizations like Harlem Grown or NYCHA. 

Because the [Wikipedia article](https://en.wikipedia.org/wiki/List_of_community_gardens_in_New_York_City) had a number of organizations on their list, the article became the main source for plotting. Additional names came from a long list provided by Growers Ground, an app that (I believe) facilitates engagement with communities gardens in one’s area. In order to plot the information, we needed to request the latitude and longitudes of each location. I slightly edited the geocode function in week 11 to include a list of values that could not be located, which in this set was due to typos and formatting errors. 

```python
indexes = []
for address in nomatch:
    newaddress = address.replace(", New York City","")
    indexes.append(results_addys.index(newaddress))
print(indexes)

```

Because the number was small, I found the indexes for each typo and replaced them with the proper address. I now had over 500, and needed to reach the 600+ found on Growers Ground. Despite their map being an open street map like the nominatim apis I was querying, many of the names not already in my list were unable to be located. 

I referred to the geocode function again, this time making sure to include the reverse geocodes to ensure the output matched the data set it was joining.

### Still to be done:
The visual narrative is there, but if I were to spend more time on this I’d look for years founded. A number of gardens on the Wiki are not active anymore, and some are newer than 


---

Previous: [← About the Project](about.md)
