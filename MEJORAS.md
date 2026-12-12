# 💡 Mejoras y arreglos pendientes — Mi Mercadito 3D

## 🐞 Arreglos / revisión
- [ ] **Probar en varios celulares** (panel de construcción lateral, botones de movimiento, cámara). Hasta ahora solo se revisó el código.
- [ ] **Rendimiento en móviles modestos:** sombras de 2048 px y reconstrucción completa de la escena en cada cambio. Ofrecer modo de gráficos bajos.
- [ ] **Guardado más seguro:** copia de respaldo por si falla `localStorage`.
- [ ] **Dependencia de CDN:** si cdnjs falla, el juego no carga. Incluir `three.min.js` en el repo.
- [ ] El panel de construcción se vuelve a dibujar con cada actualización de la interfaz; revisar que no reinicie el scroll.
- [ ] Revisar que el botón **E** no quede tapado por el panel en pantallas muy bajitas.

## 🎮 Jugabilidad
- [ ] Logros y metas ("primer $1000", "10 mapaches derrotados", "5 estrellas").
- [ ] Eventos del día: hora pico, quincena, lluvia, inspector sanitario.
- [ ] Más tipos de cliente: niño con poco dinero, regateador, VIP con propina.
- [ ] Cambiar el precio de venta de cada producto; ofertas y promociones.
- [ ] Más mejoras de personaje (cargar más cajas, reflejos contra mapaches).
- [ ] Historia con continuidad: cartas del abuelo cada cierto número de días, con metas y pistas.
- [ ] Más muebles y decoración (góndolas, mostrador de carnes, máquina de café, plantas).
- [ ] Más finales / hitos: "Mercadito del año", sucursal nueva.

## 🔊 Sonido y ambiente
- [ ] Música de fondo y efectos (caja, pasos, mapache), con botón de silenciar.
- [ ] Noche más visible: luces encendidas y letrero de abierto/cerrado.
- [ ] Clima (lluvia) con efecto visual.

## 🌍 Para compartir
- [ ] Exportar / importar partida con un código de texto.
- [ ] PWA: instalable en el celular y funciona sin internet.
- [ ] Imagen de portada para compartir (Open Graph) y favicon.
- [ ] Pantalla de título con "Continuar / Nueva partida".
- [ ] Multijugador o ranking (requiere servidor o base de datos; es lo más grande).

## 🧹 Calidad del código
- [ ] Separar el HTML, CSS y JS en archivos distintos cuando el proyecto crezca.
- [ ] Nombrar mejor las variables (el código está muy compacto).
- [ ] Pruebas simples de reinicio, guardado y construcción.

## 📌 Orden sugerido
1. Probar en celulares y arreglar lo que salga.
2. Sonido y música.
3. Logros y metas.
4. Modo gráficos bajos.
5. Exportar / importar partida y PWA.
