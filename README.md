# TICKET PARA UNO

Una página web interactiva tipo máquina tragamonedas diseñada para ayudarte a elegir qué película ver cuando no sabes qué poner. Al jalar la palanca, el sistema elige al azar un género y una película de una cartelera conectada en tiempo real.

## Acceder a la pagina: https://projects-by-fer.github.io/lucky-movies/
---

## ¿Qué hace este proyecto?

* **Selector al azar :** Al presionar la palanca, los carretes giran y eligen automáticamente un género y una película distinta cada vez.
* **Ficha completa de la película:** Muestra el póster, título, género, año de estreno, duración, director, elenco y sinopsis.
* **Guardar función en imagen:** Genera automáticamente una tarjeta descargable en formato `.png` con los datos y el póster de la película elegida para guardarla en tu galería o compartirla.
* **Buzón de recomendaciones:** Incluye un formulario emergente donde cualquier usuario puede recomendar una película, dejar su reseña y su perfil.
* **Conexión con Google Sheets:**
---
  * Lee el catálogo de películas directamente desde una hoja de cálculo pública en formato CSV.
  * Envía y guarda las nuevas recomendaciones de los usuarios en otra hoja de cálculo mediante Google Apps Script.

---

## Tecnologías utilizadas

* **HTML5:** Estructura de la página, modales y accesibilidad.
* **CSS3:** Diseño responsivo (adaptado a celular y computadora), animaciones de la palanca, carretes y franja tipo marquesina de cine.
* **JavaScript:** Lógica del sorteo, lectura de datos CSV, generación de imágenes con `<canvas>` y envío de formularios.
* **Google Sheets & Google Apps Script:** Base de datos ligera y gratuita para leer películas y recibir sugerencias sin necesidad de un servidor tradicional.

---

## Estructura de archivos

* `index.html` — Estructura principal de la cartelera, la máquina tragamonedas y el formulario de recomendaciones.
* `estiloprincipal.css` — Estilos generales, encabezado, franja animada, distribución responsiva y pie de página.
* `palancasorp.css` — Estilos y animaciones específicas de los carretes, la palanca, la tarjeta de resultados y el modal.
* `main.js` — Lógica principal, conexión con Google Sheets, dibujo del ticket descargable y envío de recomendaciones.
* *(Código de Apps Script)* — Script alojado en Google que recibe los datos del formulario (`doPost`) y los guarda en la hoja de cálculo.
---

## 👩‍💻 Autoría y Contacto

* **Desarrollado por:** Fernanda F Ibarra
