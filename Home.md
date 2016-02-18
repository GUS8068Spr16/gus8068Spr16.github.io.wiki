Welcome to the gus8068Spr16.github.io wiki!

<html>
<head>
  <title>build your own</title>
  <link rel="stylesheet" href="http://cdn.leafletjs.com/leaflet-0.7.3/leaflet.css"/>
  <script src="http://cdn.leafletjs.com/leaflet-0.7.3/leaflet.js"></script>
  <style>
    #map{ height: 100% }
  </style>
</head>
<body>

  <div id="map"></div>

  <script>

  // initialize the map
  var myPlaces = {
  "type" : "FeatureCollection",
  "features" : [
  {"type": "Feature", "properties": {"name": "Hotel Warner", "caption" : "The Hotel Warner is a unique hotel. Situated in a bustling downtown area, and featuring all the modern amenities you could hope for, it also features a rare and conscientious approach to lodging. With solar panels and geothermal heating and cooling technology, The Hotel Warner prides itself on being a green building. In addition to the technology on display, The Hotel Warner also excels at being more than a home away from home, conveniently located close to the nearby attractions. Come and discover what makes The Hotel Warner so special today! ", "image" :http://www.hotelwarner.com/blog/wp-content/uploads/2015/11/rsz__mg_2213_4_5hdri_tonemapped-1.jpg}, 
  "geometry": {"type": "Point", "coordinates": [39.96105, -75.605701]}}
  
  var map = L.map('map').setView([40.0237, -75.1723], 17);

  // load a tile layer
  L.tileLayer('http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
    {
      attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a>, Data by <a href="http://mass.gov/mgis">MassGIS</a>',
      maxZoom: 19,
      minZoom: 7
    }).addTo(map);

L.marker([39.96105, -75.605701]).addTo(map)
    .bindPopup('Hotel Warner')
    .openPopup(The Hotel Warner is a unique hotel. Situated in a bustling downtown area, and featuring all the modern amenities you could hope for, it also features a rare and conscientious approach to lodging. With solar panels and geothermal heating and cooling technology, The Hotel Warner prides itself on being a green building. In addition to the technology on display, The Hotel Warner also excels at being more than a home away from home, conveniently located close to the nearby attractions. Come and discover what makes The Hotel Warner so special today! );
	
L.marker([39.890111,-75.475477]).addTo(map)
    .bindPopup('Linvilla Orchards')
    .openPopup(Linvilla hosts a variety of family-friendly events and festivals throughout the year that are usually themed according to the produce of the season. Hayrides, tours, fruit and vegetable picking and swimming are offered daily in season.);	

L.marker([39.8712,-75.6747]).addTo(map)
    .bindPopup('Longwood Garden')
    .openPopup(Longwood Gardens consists of over 1,077 acres of gardens, woodlands, and meadows in Kennett Square, Pennsylvania, United States in the Brandywine Creek Valley);
    
	L.marker([39.5853,-75.1247]).addTo(map)
    .bindPopup('Japanese Tea House')
    .openPopup(Pause on the teahouse porch to savor a tranquil moment and catch the reflection of this special place in the quiet pond.).addTo(map)
	
    L.marker([39.98431,-75.2123]).addTo(map)
    .bindPopup('Horticulture Center')
    .openPopup(With a small pond, a creek, a wetland and a network of paths, picnics are a favorite family activity at this historic arboretum in Fairmount Park.).addTo(map)
	
	L.marker([40.05462,-75.2181]).addTo(map)
    .bindPopup('Valley Green')
    .openPopup(Wissahickon Valley Park is a rustic, natural park that offers numerous hiking, biking, horseback riding, and other recreational opportunities. Forbidden Drive is a well traveled biking, walking, and bridle trail that follows the Wissahickon from Manayunk through the Valley. There are also miles of side trails that wind through the wooded hillside.).addTo(map)
	
	L.marker([40.05462,-75.2181]).addTo(map)
    .bindPopup('Valley Green Inn')
    .openPopup(The Valley Green Inn is one of the most beloved places in Fairmount Park. And what’s not to love? The place offers great food, welcoming porches in the summer, warm fireplaces in the winter and an unparalleled setting.).addTo(map)
	
	L.marker([39.98376,-75.2031]).addTo(map)
    .bindPopup('Kelly Drive')
    .openPopup(The Schuylkill River Trail parallels Kelly Drive along the east side of the Schuylkill in Philadelphia and is one of the region's most popular running and jogging  paths.).addTo(map)
	
	L.marker([39.988,-75.207]).addTo(map)
    .bindPopup('Belmont Plateau')
    .openPopup(Belmont Plateau attracts runners, bikers, Frisbee enthusiasts … and is "place where everybody goes", words from Philly's own Will Smith).addTo(map)
	
	L.marker([40.0208,-75.2128]).addTo(map)
    .bindPopup('Fairmount Park')
    .openPopup(Historic, big park with walking trails, sports fields, gardens, public art & a reservoir).addTo(map)
	
	
	
	var circle = L.circle([40.0237, -75.1723], 100, {
    color: 'red',
    fillColor: '#ffffff',
    fillOpacity: 0.5
}).addTo(map);
  </script>
</body>
</html>
