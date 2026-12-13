# 🎟️ TICKET PARA UNO

Una página web interactiva tipo máquina tragamonedas diseñada para ayudarte a elegir qué película ver cuando no sabes qué poner. Al jalar la palanca, el sistema elige al azar un género y una película de una cartelera conectada en tiempo real.

---

## ✨ ¿Qué hace este proyecto?

* **Selector al azar (Palanca):** Al presionar el botón, los carretes giran y eligen automáticamente un género y una película distinta cada vez.
* **Ficha completa de la película:** Muestra el póster, título, género, año de estreno, duración, director, elenco y sinopsis.
* **Guardar función en imagen:** Genera automáticamente una tarjeta descargable en formato `.png` con los datos y el póster de la película elegida para guardarla en tu galería o compartirla.
* **Buzón de recomendaciones:** Incluye un formulario emergente donde cualquier usuario puede recomendar una película, dejar su reseña y su contacto.
* **Conexión con Google Sheets:** 
  * Lee el catálogo de películas directamente desde una hoja de cálculo pública en formato CSV.
  * Envía y guarda las nuevas recomendaciones de los usuarios en otra hoja de cálculo mediante Google Apps Script.

---

## 🛠️ Tecnologías utilizadas

* **HTML5:** Estructura de la página, modales y accesibilidad.
* **CSS3:** Diseño responsivo (adaptado a celular y computadora), animaciones de la palanca, carretes y franja tipo marquesina de cine.
* **JavaScript (Vanilla):** Lógica del sorteo, lectura de datos CSV, generación de imágenes con `<canvas>` y envío de formularios.
* **Google Sheets & Google Apps Script:** Base de datos ligera y gratuita para leer películas y recibir sugerencias sin necesidad de un servidor tradicional.

---

## 📂 Estructura de archivos

* `index.html` — Estructura principal de la cartelera, la máquina tragamonedas y el formulario de recomendaciones.
* `estiloprincipal.css` — Estilos generales, encabezado, franja animada, distribución responsiva y pie de página.
* `palancasorp.css` — Estilos y animaciones específicas de los carretes, la palanca, la tarjeta de resultados y el modal.
* `main.js` — Lógica principal, conexión con Google Sheets, dibujo del ticket descargable y envío de recomendaciones.
* *(Código de Apps Script)* — Script alojado en Google que recibe los datos del formulario (`doPost`) y los guarda en la hoja de cálculo.

---

## 🚀 Cómo usarlo o probarlo

1. Descarga o clona los archivos del proyecto en una misma carpeta.
2. Abre el archivo `index.html` en cualquier navegador web moderno (o súbelo a un servicio gratuito como **GitHub Pages**).
3. Asegúrate de tener conexión a internet para que se cargue la base de películas y las imágenes desde Google.

---

## 👩‍💻 Autoría y Contacto

* **Desarrollado por:** Ana Fernanda Flores Ibarra
* **Instagram del proyecto:** [@bysmoke.movies](https://instagram.com/bysmoke.movies)
* **GitHub:** [bysmoke-ticketparauno](https://github.com/bysmoke-ticketparauno)
