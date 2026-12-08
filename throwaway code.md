```html
<div class="pyodide-snippet">
<textarea rows="9" spellcheck="false" style="width: 100%; font-family: monospace;">
import json

import pandas as pd
import plotly.express as px
import plotly.graph_objects as go

with open("FRESH_Food_Stores_Zoning_Boundaries.geojson", "r", encoding="utf-8") as file:
    district_shapes = json.load(file)

# 2. Build a DataFrame with one row per shape.
#    "name" must match a property inside each feature.
fresh_zones = pd.DataFrame({
    "name": [feat["properties"]["name"] for feat in district_shapes["features"]],
})
fresh_zones["value"] = range(len(df)) # data frame is 3 rows long, generates a unique color for each row

# 3. Plot
fig = px.choropleth_map(
    fresh_zones,
    geojson=district_shapes,
    locations="name",                   # DataFrame column
    featureidkey="properties.name",     # matching property path in the GeoJSON
    color="value", # we don't have any actual values, but the range above provides different values for each type
    center={"lat": 40.7128, "lon": -74.0060},  # centering the map on NYC
    zoom=9.5,
    map_style="carto-positron",
    opacity=0.3,
)
fig.update_layout(margin=dict(l=0, r=0, t=0, b=0))

garden_locations = pd.read_csv('garden_data_with_latlong.csv')

garden_map = go.Scattermap(
    lat=garden_locations["lat"],
    lon=garden_locations["long"],
    name="Community Garden locations",
    text=garden_locations["name"],
    hoverinfo="text",
    mode="markers",
    marker=dict(size=7, color="green")
)

fig.add_trace(garden_map)

fig.show()

fig.write_html("my_map.html", include_plotlyjs="cdn")

</textarea>
<button>Run</button>
<pre></pre>
</div>
<script src="assets/pyodide-snippet.js"></script>
```
    #housenum = results2["address"]["house_number"]
   # road = results2["address"]["road"]
   # if housenum is None:
   #     address = road
    #else:
     #   address = f"{housenum} {road}"
