# 📋 Estado actual de Mi Mercadito 3D

## ✅ Lo que ya tiene el juego

### Historia y arranque
- **Prólogo tipo cinemática** (7 escenas): Don Chuy, el abuelo, se jubila; el mercadito queda abandonado; llegan mapaches; la carta con la llave; tienes $250 y ganas de abrir.
  - Avanza solo o con toque / Enter / Espacio / →. Se salta con **Saltar** o Esc.
  - Se puede volver a ver desde ☰ Menú → 🎬 Prólogo.
- **Tutorial** de 6 pasos (incluye ponerle nombre a tu mercado, que sale en un cartel gigante).

### Juego base
- Cámara en primera persona (WASD + mouse; botones y arrastre en celular).
- Ciclo de día (8 AM – 8 PM) con reloj y barra de progreso.
- Dinero, reputación (⭐), propinas y ganancias del día.
- Pedir cajas en la computadora del mostrador (MercaPOS 2000), recibirlas en el muelle, llevarlas al almacén, abrirlas y surtir muebles.
- Clientes que entran, escogen producto, hacen fila y pagan; se van felices o enojados.
- Basura que hay que limpiar; botes de basura que la reducen.
- **Mapaches ladrones** que se combaten con Enter.
- Abrir / cerrar el local.

### Productos (11)
🥤 Refresco · 🍪 Galletas · 🥖 Pan · 🧃 Jugo · 🍫 Chocolate · 🍿 Papitas · 🥛 Leche · 🍦 Helado
Especiales (se desbloquean con días y dinero): 🧁 Pastelito · 🥩 Carne fría · 🍷 Vino

### Construcción (☰ Menú → 🔨 Construir)
- **Muebles:** Estante, Panadería, Refri (cada uno acepta solo ciertos productos).
- **Útiles:** Caja, Bote de basura, Banca de espera, Letrero LED.
- **Decoración:** Florero, Globos, Cuadro, Puesto de frutas, Tapete.
- **Herramientas:** Rotar mueble, Demoler (reembolsa 50 %), Girar al poner (tecla R).
- **Color de piso** y **color de pared** (7 colores cada uno, en secciones separadas).
- Panel de construcción **pegado a la derecha**, con scroll vertical, botón **✖ Cerrar** y tecla Esc.

### Negocio
- 📐 Ampliar el local (hasta 14 × 9).
- 💳 Contratar cajero y 🧹 limpiador (con sueldo diario).
- **Mejoras (6):** zapatos veloces, estantes ampliados, clientes pacientes, entrega exprés, publicidad, bate de beisbol.

### Extras
- Tamaño de interfaz ajustable (4 niveles).
- Guardado automático cada 5 s en el navegador.
- 🔄 Reiniciar con confirmación (ya no se traba).

## 🛠️ Cambios hechos en esta sesión
1. Menú de construir: movido a la derecha, solo scroll vertical, piso y pared separados.
2. Botón de cerrar el menú de construir + tecla Esc.
3. Prólogo cinematográfico antes del tutorial.
4. Corrección del reinicio (se congelaba por faltar `S.up` / `S.unl` y quedar el menú abierto).

## 🎯 Lo que podemos hacer ahora (sin servidor, en el mismo archivo)
Ordenado de más fácil / mayor impacto a más trabajo:

1. **Sonido y música**: música de fondo, caja registradora, pasos, golpe al mapache, botón de silenciar.
2. **Logros y metas** con una pantalla de logros.
3. **Modo gráficos bajos** (menos sombras) para celulares modestos.
4. **Exportar / importar partida** como código de texto.
5. **Cambiar precios** de venta por producto y **ofertas**.
6. **Eventos del día** (hora pico, quincena, lluvia, inspector).
7. **Más tipos de cliente** (niño, regateador, VIP).
8. **Cartas del abuelo** cada ciertos días como misiones.
9. **Instalable como app (PWA)** + imagen para compartir en redes.
10. **Guardar Three.js dentro del proyecto** para no depender del CDN.
