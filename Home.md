<html>
	<head>
		<title>Menu Desplegable</title>
		<style type="text/css">
			
			* {
				margin:0px;
				padding:0px;
			}
			
			#header {
				margin:auto;
				width:500px;
				font-family:Arial, Helvetica, sans-serif;
			}
			
			ul, ol {
				list-style:none;
			}
			
			.nav > li {
				float:left;
			}
			
			.nav li a {
				background-color:#000;
				color:#fff;
				text-decoration:none;
				padding:10px 12px;
				display:block;
			}
			
			.nav li a:hover {
				background-color:#434343;
			}
			
			.nav li ul {
				display:none;
				position:absolute;
				min-width:140px;
			}
			
			.nav li:hover > ul {
				display:block;
			}
			
			.nav li ul li {
				position:relative;
			}
			
			.nav li ul li ul {
				right:-140px;
				top:0px;
			}
			
		</style>
	</head>
	<body background="E:\ipnw.jpg">
		<marquee bgcolor=white direction=left>David Hernández Soto 2IM13</marquee>
		<div id="header">
			<ul class="nav">
				<li><a href="file:///E:/Pagina%20web/carrera%20tecnica.html">1.Carrera tecnica</a></li>
				<li><a href="file:///E:/Pagina%20web/carrera%20superior.html">2.Carrera superior</a>
				<li><a href="file:///E:/Pagina%20web/Teatro%20guiñol.html">3.Teatro Guiñol</a>
			        <li><a href="file:///E:/Pagina%20web/obra%20en%20equipos.html">4.Obra en equipo</a></li>
				<li><a href="file:///E:/Pagina%20web/museo.html">5.Visita un museo</a></li>
				<li><a href="file:///E:/Pagina%20web/conociendome.html">6.Conociendome a mi</a></li>
		</div>
	</body>
</html>
