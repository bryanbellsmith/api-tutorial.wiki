<!DOCTYPE html>
<html>
<body>

<h1>My First Google Map</h1>
<!-- https://www.w3schools.com/graphics/google_maps_intro.asp -->

<div id="googleMap" style="width:100%;height:400px;"></div>

<script>
function myMap() {
  var stavanger = new google.maps.LatLng(58.983991,5.734863);
  var amsterdam = new google.maps.LatLng(52.395715,4.888916);
  var london = new google.maps.LatLng(51.508742,-0.120850);

  var myCenter = new google.maps.LatLng(51.508742,-0.120850);
  var mapCanvas = document.getElementById("googleMap");
  var mapOptions = {center: myCenter, 
                  zoom: 5,
                  zoomControl: true,
                  zoomControlOptions: {style: google.maps.ZoomControlStyle.SMALL}
                  };
  var map = new google.maps.Map(mapCanvas, mapOptions);
  //var marker = new google.maps.Marker({position:myCenter, animation:google.maps.Animation.BOUNCE, icon:"https://www.w3schools.com/graphics/pinkball.png"});
  var marker = new google.maps.Marker({position:myCenter});
  marker.setMap(map);
  var myTrip = [stavanger,amsterdam,london];
  var flightPath = new google.maps.Polyline({
    path:myTrip,
    strokeColor:"#0000FF",
    strokeOpacity:0.8,
    strokeWeight:2
  });
  flightPath.setMap(map);
  var infowindow = new google.maps.InfoWindow({
    content: "Hello World!"
  });
  //infowindow.open(map,marker);
    
  // Zoom to 9 when clicking on marker
  google.maps.event.addListener(marker,'click',function() {
    var pos = map.getZoom();
    //map.setZoom(9);
    map.setCenter(marker.getPosition());
    //window.setTimeout(function() {map.setZoom(pos);},3000);
    infowindow.open(map,marker);
  });
}
</script>

<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyCI-XSWzlRSvBgikwXAXV5DSXNxYFF-xCE&callback=myMap"></script>

</body>
</html>