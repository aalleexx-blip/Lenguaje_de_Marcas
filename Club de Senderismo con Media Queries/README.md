Sobre el Contenedor, A 360 px y 768 px sale scroll horizontal porque tiene width: 960px fijo.

Viewport (head) Falta <meta name="viewport"> en index.html, así que en móvil no se escala bien al ancho de la pantalla.

#rutas, en pantallas pequeñas siguen saliendo 3 columnas apretadas porque tiene grid-template-columns: repeat(3, 1fr) fijo.

.galeria-contenedor Las 3 polaroids siguen en una sola fila y se aplastan porque usa display: flex y alto fijo (220px), además .p2 baja 15px.

Opiniones A 768 px siguen encerradas en una caja de 170px con scroll en vez de verse repartidas en columnas.   