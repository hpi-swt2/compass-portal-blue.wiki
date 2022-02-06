# Preparation
* install [JOSM](https://josm.openstreetmap.de/)
* add the indoorHelper and PicLayer [Plugin](https://josm.openstreetmap.de/wiki/Help/Preferences/Plugins) to JOSM
* get the images of the “Rettunspläne”,  you might want to use some kind of document scanner or image editing software to fix camera distortions (eg. make right angles right again)

# Modelling
## [video demo](https://drive.google.com/file/d/1p_OxPSQly3s1q4aV6v-JtyPppKp8O-0p/view)
* open josm and click on the green arrow _Download map data …_ button
* zoom in on the HPI and make a selection that includes the building you want to model, then click on the download button
* click on the _Imagery_ item in the menu bar and select _New picture layer from file_ and choose your Rettungsplan file
* in the layers window/panel select the new picture layer
* now you can position, scale, … it with the tools on the left side (for some reason the Rettungpläne and the osm data seem to be a little bit off)
* under the _File_ menu bar item create a _New layer_
* select the building in the old layer and copy it with ctrl + c
* switch to the new layer and insert the building ctrl + alt + v
* select the _draw nodes_ tool in the left item bar and start to model the outline of a room
* after connecting the last point with the starting point add the room info in the indoor mapping helper window (level, object and name) and click apply; do this for every room
* when finished delete the original building outline as well as nodes eg. doors that you have copied, you can use alt + left click to cycle through overlapping selections
* to delete click the delete button on your keyboard
* under _File_ click _save as_ and save the file as geojson
![tagging example](https://wiki.openstreetmap.org/w/images/6/63/Indoor2.0_elements.svg)

# Additional Information
* the language seems to affect the export of the geojson. JOSM should therefore be set to English preferably.
* [simple indoor tagging](https://wiki.openstreetmap.org/wiki/Simple_Indoor_Tagging) schema
* we have not yet decided on how to model doors, stairs and so on
* under edit you can find angle snapping option that can be useful for creating rooms with right angles
* to finish the interaction of the draw tool select another tool, press escape or click on an existing drawn point
* https://2020.foss4g-oceania.org/hubs/perth/assets/presos/Nimalika%20Fernando%20-%20Let%27s%20map%20indoors:%20starting%20indoor%20mapping%20with%20OSM.pdf
* [https://www.youtube.com/watch?v=Q4Fyd5DQZpA](https://www.youtube.com/watch?v=Q4Fyd5DQZpA)







