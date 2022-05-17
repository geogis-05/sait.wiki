<!DOCTYPE html>
<html lang="ru">
<head>
	<meta charset="utf-8" />
	<title>Карта объектов-достопримечательностей</title>
	<meta http-equiv="X-UA-Compatible" content="IE=edge" />
	<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
	<link rel="stylesheet" href="js/leaflet/leaflet.css" />
	<link rel="stylesheet" href="js/leaflet-markercluster/MarkerCluster.css" />
	<link rel="stylesheet" href="js/leaflet-markercluster/MarkerCluster.Default.css" />
	<link rel="stylesheet" href="css/main.css" />
</head>

<body>
	
	<div class="map" id="js-map"></div>

	<aside class="object js-object">
		<button class="object__close js-object-close"></button>
		<div class="object__title js-object-title"></div>
		<div class="object__img">
			<img src="" alt="" class="img-absolute js-object-img">
		</div>
		<div class="object__descr js-object-descr"></div>
	</aside>
	
	<script src="js/jquery/jquery-3.5.1.min.js"></script>
	<script src="js/leaflet/leaflet.js"></script>
	<script src="js/leaflet-markercluster/leaflet.markercluster.js"></script>
	<script src="js/common.js"></script>
	<script type="text/javascript" src="dist/leaflet-control-credits.js"></script>
	<link rel="stylesheet" href="dist/leaflet-control-credits.css" />
	</body>
</html>