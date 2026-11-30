# Instagram tanda 3 — @appifynative

Piezas nuevas en español e inglés para publicar del 17 de diciembre (17:00, hora de Bogotá) al 31 de diciembre de 2026,
después de las tandas 1 y 2.

- `carruseles/ES|EN/<id>/01.png…`: carruseles 4:5 (1080×1350) de 5 o 6 láminas.
- `imagenes/ES|EN/<id>-ES|EN.png`: imágenes sueltas 4:5 con una frase de la web. Algunas llevan una captura real de
  DemoStore y otras son solo texto.
- `slideshows/ES|EN/<id>-ES|EN.mp4`: slideshows 9:16 (1080×1920) con transiciones y música, sin voz (−14 LUFS). Algunas
  láminas llevan una grabación real de DemoStore dentro del iPhone.
- `plan.json`: cada pieza con su id, tipo, idioma, prioridad, archivo(s), caption y el alt de cada lámina.
  - **Prioridad 1**: las piezas más fuertes.
  - **`cuando`**: fechas sugeridas. Las de fin de año van del 26 al 31 de diciembre y las de temporadas del 17 al 24.
    Las piezas sin `cuando` van cualquier día.

## Temas

Esta tanda trae temas que la tanda 2 no tocó y ángulos nuevos:

- Los mitos de tener una app.
- ¿No tienes tienda?
- Un solo equipo para la web, el e-commerce y la app.
- Quién está detrás: el fundador, con el texto de la web y sin foto.
- Qué pasa después del lanzamiento.
- Qué cambia entre marcas y qué no.
- Fidelización.
- Plan para 2027: arrancar en enero. Sin promociones ni descuentos.
- Diseño inmersivo.
- Recuperar el control del canal.

## Edición

La edición es distinta de la tanda 2:

- **Láminas**:
  - Marco fino redondeado y fondo de puntos.
  - Palabras clave con el degradado del logo. En fondo claro van subrayadas y sobre lima, en recuadro negro.
  - Número grande en contorno.
  - Texto abajo a la izquierda.
  - Teléfonos inclinados que se salen del cuadro.
  - El puntero de la marca.
  - Barra de progreso por segmentos.
- **Slideshows**:
  - Paneo lateral lento.
  - Otras transiciones.
  - Grabaciones reales dentro del iPhone.

## Reglas que cumplen

Un chequeo automático las revisa: `node redes/tanda3/validar.mjs`.

- Todo el texto sale de la web (`SaaS Web/src/locale/content.js`).
- Sin precios ni cifras de éxito, sin notificaciones push y sin promociones ni descuentos.
- Apple Pay y wallet digital van siempre con asterisco y su nota: «* Apple Pay y wallet digital van en el plan
  Enterprise.» / «* Apple Pay and digital wallet are part of the Enterprise plan.»
- Las piezas en inglés solo mencionan Stripe: ni pesos ni Mercado Pago. Por eso la imagen i21 (Dulce Nube) va solo en
  español y la portada de c18 en inglés lleva dos marcas en vez de tres.
- Las marcas son de demostración y lo dicen. Los clientes y las direcciones de los carritos son inventados.
- Las capturas de la app están en español también en las piezas en inglés, porque DemoStore solo tiene interfaz en
  español.
- Se usa el logo oficial (`Imagenes/Logo final /`).
- Cada caption cierra con: «Agenda una demo en appifynative.com (link en la bio) o escríbenos por DM.» / «Book a demo
  at appifynative.com (link in bio) or send us a DM.»

## Rehacer

Desde `AppifyVIDEO_Remotion/`:

```bash
node redes/tanda3/build.mjs
```

- Los textos están en `redes/tanda3/piezas.mjs`.
- `solo=c13,i11` rehace solo esas piezas.
- `sin-video` salta los slideshows.
- La música es la pista propia `appify-funky-1` (`scripts/musica-sola.sh`).
