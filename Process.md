
[← Back to home](README.md)

## Background/Process

The data presented is from Wikipedia, NYC Open Data, and growersground.com.

While there are a number of maps plotting the vast amount of community gardens in the city, they all vary in number due to a lack of updates. The Open Data amount was the most up to date, but primarily focused on NYC GreenThumb gardens, excluding gardens and farms operated by other organizations like Harlem Grown or NYCHA. 

Because the [Wikipedia article](https://en.wikipedia.org/wiki/List_of_community_gardens_in_New_York_City) had a number of organizations on their list, the article became the main source for plotting. Additional names came from a long list provided by Growers Ground, an app that (I believe) facilitates engagement with communities gardens in one’s area. In order to plot the information, we needed to request the latitude and longitudes of each location. I slightly edited the [geocode function](https://github.com/craigfahner/INFO-664/blob/main/week11/week11_scratch.ipynb) in week 11 to include a list of values that could not be located, which in this set was due to typos and formatting errors. 

```python
indexes = []
for address in nomatch:
    newaddress = address.replace(", New York City","")
    indexes.append(results_addys.index(newaddress))
print(indexes)

```

Because the number of unfindable addresses was small, I found the indexes for each typo and replaced them with the proper address. 

```python
for i, index in enumerate(indexes):
    print(f"{i}. {index} - {community_garden_data["location"][index]}")

for index in indexes[17:]:
    print(f"{index}: {results_list[index]}")
    newquery = f"{input("new query:")}, New York City"
    results_list[index] = geocode(newquery)
    print(results_list[index])
```

I now had over 500 items in my dataset, and wanted to reach the 600+ found on Growers Ground. Despite their map being an open street map like the nominatim apis I was querying, many of the names not already in my list were unable to be located. 


I referred to the geocode function again, this time making sure to include the reverse geocodes to ensure the output matched the data set it was joining. (I still have a ways to go with this one)

```python
def geocode(query):
    """Look up a place name or address. Return a dictionary with its coordinates, or None."""
    params = {"q": query, "format": "jsonv2", "addressdetails": 1, "hierarchy": 1, "limit": 1}
    response = requests.get(url, params=params, headers=headers)
    

    time.sleep(1)                  # be polite: no more than one request per second

    if not response.ok:            # for example, a 403 or 429 error
        print("request failed:", response.status_code, "for", query)
        return None

    results = response.json()
    
    if len(results) == 0:
        print("no match for:", query)
        nomatch.append(query)
        return None
      
    place = results[0]

    reverse_params = {"lat": place["lat"], "lon": place["lon"], "format": "jsonv2"}
    rev_response = requests.get("https://nominatim.openstreetmap.org/reverse", params=reverse_params, headers=headers)
    results2 = rev_response.json()
    addresselmnts = results2["display_name"].split(",")
    address = addresselmnts[0] + addresselmnts[1]

    return {
        #"allinfo": results2,
        "query": query,
        "name": place["name"],
        "location": address, 
        "managed_by": "",
        "lifetime": "",
        "about": place["addresstype"],
        "lat": float(place["lat"]),
        "lon": float(place["lon"]),
    }
```

### Still to be done:
The visual narrative is there, but if I were to spend more time on this I’d look for years founded. A number of gardens on the Wiki are not active anymore, and some are newer than the rest. I would, ideally, color the markers based on whether or not it were still active.

I am also curious as to what kinds of supermarkets came from this. Given that the FRESH program appeals to business owners and developers, there could be a number of ways in which people are negatively or positively impacted by the program. If I were to further my research, I would conduct a statistical survey of food accessibility through analysis of food and housing prices in each respective zone.


---

Previous: [← Home](README.md)
