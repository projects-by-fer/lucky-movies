# TICKET PARA UNO

Una página web interactiva tipo máquina tragamonedas diseñada para ayudarte a elegir qué película ver cuando no sabes qué poner. Al jalar la palanca, el sistema elige al azar un género y una película de una cartelera conectada en tiempo real a la **API de TMDb**.

* Acceder a la página: https://projects-by-fer.github.io/lucky-movies/
---

## ¿Qué hace este proyecto?

* **Selector al azar:** Al presionar la palanca, los carretes giran y eligen automáticamente un género y una película distinta cada vez (evitando repetir el último título).
* **Cartelera en tiempo real (TMDb API):** Consulta automáticamente los géneros y las películas más populares en español (`es-MX`) directamente desde The Movie Database (TMDb).
* **Ficha completa de la película:** Al elegir un título, consulta sus detalles bajo demanda para mostrar póster, título, género, año de estreno, duración, director, elenco principal (hasta 5 integrantes) y sinopsis.
* **Guardar función en imagen:** Genera automáticamente una tarjeta descargable en formato `.png` (`1200×1400 px`) con los datos y el póster de la película elegida para guardarla en tu galería o compartirla (`navigator.share`).
* **Buzón de recomendaciones:** Incluye un formulario emergente donde cualquier usuario puede recomendar una película, dejar su reseña y su perfil.
* **Conexión con Google Sheets & Apps Script:**
  * Envía y guarda las nuevas recomendaciones de los usuarios en una hoja de cálculo mediante Google Apps Script (`doPost`), validando los campos y protegiendo la escritura con `LockService`.

---

## Tecnologías utilizadas

* **HTML5:** Estructura de la página, modales (`<dialog>`) y accesibilidad.
* **CSS3:** Diseño responsivo (adaptado a celular y computadora), animaciones de la palanca, carretes y franja tipo marquesina de cine.
* **JavaScript:** Lógica del sorteo, consumo de la API de TMDb (`fetch`), generación de imágenes con `<canvas>` y envío de formularios.
* **TMDb API (v3):** Fuente en tiempo real del catálogo de películas, géneros, pósters, créditos y sinopsis.
* **Google Sheets & Google Apps Script:** Base de datos ligera y gratuita para recibir y almacenar sugerencias de los usuarios sin necesidad de un servidor tradicional.

---

## Estructura de archivos

* `index.html` — Estructura principal de la cartelera, la máquina tragamonedas y el formulario de recomendaciones.
* `estiloprincipal.css` — Estilos generales, encabezado, franja animada, distribución responsiva y pie de página.
* `palancasorp.css` — Estilos y animaciones específicas de los carretes, la palanca, la tarjeta de resultados y el modal.
* `main.js` — Lógica principal, conexión con la API de TMDb, dibujo del ticket descargable y envío de recomendaciones.
* `guardar-recomendacion.gs` — Script alojado en Google Apps Script que recibe los datos del formulario (`doPost`) y los guarda en la hoja de cálculo.
---
* **Desarrollado por:** Fernanda F Ibarra

