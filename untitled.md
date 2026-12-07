# My Cool New Pageee :P
{'allinfo': {'place_id': 414148771,
  'licence': 'Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright',
  'osm_type': 'way',
  'osm_id': 1051747639,
  'lat': '40.6861535',
  'lon': '-73.9569259',
  'category': 'place',
  'type': 'house',
  'place_rank': 30,
  'importance': 9.99999999995449e-06,
  'addresstype': 'place',
  'name': '',
  'display_name': '100, Quincy Street, Clinton Hill, Brooklyn, Kings County, New York, 11238, United States',
  'boundingbox': ['40.6861035', '40.6862035', '-73.9569759', '-73.9568759']},
 'query': '100 Quincy Street, New York City',
 'name': '',
 'address': '100, Quincy Street, Clinton Hill, Brooklyn, Kings County, New York, 11238, United States',
 'type': 'house',
 'lat': 40.6861535,
 'lon': -73.9569259}

 return {
        "allinfo": place,
        "query": query,
        "name": place["name"],
        "location": address[0]+address[1],
        "managed_by": "",
        "lifetime": "",
        "about": 
        "lat": float(place["lat"]),
        "lon": float(place["lon"]),

 if len(results) == 0:          # nothing matched
        print("no match for:", query)
        nomatch.append(query)
        return None

    place = results[0]
    address = place["display_name"].split(",")

    return {
        "allinfo": place,
        "query": query,
        "name": place["name"],
        "location": address[1]+" "+address[2],
        "managed_by": "",
        "lifetime": "",
        "about": place["addresstype"],
        "lat": float(place["lat"]),
        "lon": float(place["lon"]),
#{'name': 'Moravian Community Garden', 'location': '1657 Victory Blvd.', 'managed_by': '', 
#'lifetime': '', 'about': 'church garden', 'borough': 'Staten Island', 'lat': '40.6135294', 'long': '-74.1192591'}



reverse_params = {"lat": 40.6913, "lon": -73.9630, "format": "jsonv2"}

response = requests.get("https://nominatim.openstreetmap.org/reverse", params=reverse_params, headers=headers)

print(response.json()["display_name"])

