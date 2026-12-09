
Prueba tecnica 1, pag Valhalla Startup

Nombre: Laura Melisa Ramirez 
Clan: Ubuntu
Cohorte: 8+

Enlace repositorio: https://github.com/lauramelisarb-hash/valhalla-landing--Laura---Ramirez-.git

Sitio publicado: https://lauramelisarb-hash.github.io/valhalla-landing--Laura---Ramirez-/

Movil y escritorio: Los pantallazos estan en la carpeta de img


## Decisiones técnicas

### 1. Uso de etiquetas semánticas HTML

Utilicé etiquetas como `<header>`, `<nav>`, `<main>`, `<section>` y `<footer>` para organizar el contenido de la página. Elegí estas etiquetas porque cada una cumple una función específica y permite que el código sea más ordenado, fácil de entender y mantener.

### 2. Uso de Flexbox y Grid en CSS

Utilicé Flexbox para organizar elementos que necesitaban alinearse en una misma fila, como los elementos del menú de navegación. También utilicé CSS Grid en las secciones que necesitaban distribuir su contenido en columnas, porque permite organizar mejor los elementos y mantener una estructura visual equilibrada.

### 3. Menú de navegación sin JavaScript

Decidí construir el menú utilizando únicamente HTML y CSS. Utilicé enlaces HTML para dirigir al usuario a las diferentes secciones de la página mediante sus identificadores (`id`). De esta manera, logré una navegación sencilla y funcional.

### 4. Uso de IA

Utilice la IA para la creacion de class y los id, para que quedaran coherentes y utilizados en ingles. 
Tambien la use para explicacion del carrusel de la parte de los testimonios. 

## Promt:
Ayudame a crear class y id, deben ser en ingles, es para una pag que se llama Valhalla es una startup de Medellín que audita la calidad y la seguridad del software de
pymes latinoamericanas. 
Tiene estas secciones: Navegación: Inicio · Nosotros · Servicios · Preguntas · Testimonios

## Respuesta: 
¡Claro! Para la página de Valhalla, te recomiendo usar nombres en inglés que sean sencillos, descriptivos y fáciles de recordar.

Podemos organizar las clases e IDs así:
1. Navegación (Navbar)
Elemento	Clase (class) o ID (id)
Barra de navegación	navbar
Logo	logo
Lista de enlaces	nav-links
Enlace Inicio	nav-home
Enlace Nosotros	nav-about
Enlace Servicios	nav-services
Enlace Preguntas	nav-faq
Enlace Testimonios	nav-testimonials


2. Secciones principales
Para las secciones, puedes utilizar estos IDs:
Sección	ID
Inicio	home
Nosotros	about
Servicios	services
Preguntas frecuentes	faq
Testimonios	testimonials


3. Clases adicionales
Estas clases te pueden servir para organizar los elementos dentro de cada sección:
Elemento	Clase
Contenedor principal	container
Título de sección	section-title
Texto descriptivo	section-description
Botón principal	primary-button
Tarjeta de servicio	service-card
Tarjeta de testimonio	testimonial-card
Pregunta	faq-question
Respuesta	faq-answer

## Promt: 
Podrias explicarme como crear un carrusel, tanto lo que debe contener HTML y CSS para la parte de testimonios, donde no se utilice JavaScript

## Respuesta: 
¡Claro! Vamos a crear un carrusel de testimonios para Valhalla utilizando únicamente HTML y CSS, sin JavaScript ni librerías.

La idea es que los testimonios se puedan desplazar horizontalmente mediante botones de navegación (flechas), utilizando una propiedad de CSS llamada scroll-snap.

Carrusel de testimonios – Valhalla
1. Elementos que debe contener el HTML
Elemento	Función
section	Sección general de testimonios.
h2	Título: "Lo que dicen nuestros clientes".
carousel-container	Contenedor visible del carrusel.
carousel-track	Contiene todas las tarjetas.
testimonial-card	Tarjeta individual de cada testimonio.
p	Comentario del cliente.
h3	Nombre del cliente.
span	Cargo o empresa del cliente.
a	Enlaces para navegar entre testimonios.

2. Propiedades CSS necesarias
Propiedad	¿Para qué sirve?
display: flex	Organiza las tarjetas horizontalmente.
gap	Separa las tarjetas.
overflow-x: auto	Permite desplazamiento horizontal.
scroll-behavior: smooth	Hace suave el desplazamiento.
scroll-snap-type	Ajusta el desplazamiento a cada tarjeta.
scroll-snap-align	Define dónde se detiene cada tarjeta.
min-width	Establece el ancho mínimo de las tarjetas.
padding	Agrega espacio interno.
border-radius	Redondea las esquinas.
box-shadow	Agrega sombra a las tarjetas.

3. Elementos adicionales de diseño
- Título centrado.
- Tarjetas con fondo blanco.
- Separación entre testimonios.
- Nombre y cargo diferenciados visualmente.
- Indicadores o números para navegar entre testimonios.
- Diseño adaptable a celulares y computadores (Responsive Design).

4. Consideraciones importantes
- No utilizar JavaScript.
- Utilizar Flexbox para organizar las tarjetas.
- Utilizar enlaces HTML con id para navegar entre testimonios.
- Utilizar CSS para los efectos visuales y el desplazamiento.
- Utilizar etiquetas semánticas como section y article.
Objetivo: crear un carrusel horizontal, visualmente atractivo y sencillo de navegar, donde los visitantes puedan conocer las experiencias de clientes de Valhalla.

### 5. Retos

Tuve algunas dificultades para organizar las columnas y filas, pero al leer la documentacion logre organizarlo, tambien para realizar algunas cosas desde git, pero lo solucione. 

### 6. Adicional

Utilice un repositorio base, del desarrollo de una prueba tecnica anterior el cual usea como material de apoyo para estudiar y resolver esta prueba tecnica. 