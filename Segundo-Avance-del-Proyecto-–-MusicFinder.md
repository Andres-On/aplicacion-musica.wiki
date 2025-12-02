Segundo Avance del Proyecto – MusicFinder

En esta segunda entrega del proyecto MusicFinder, presento un avance significativo en el desarrollo de la aplicación móvil, superando ampliamente la fase inicial en la que solo se exponía la idea general y los objetivos del sistema. Esta versión ya cuenta con la estructura visual completa, las tres pantallas principales (activities) creadas, los layouts diseñados en XML y una implementación inicial funcional que permite navegar entre las vistas mediante botones y código Kotlin. Aunque aún falta integrar las APIs externas que proporcionarán la información real de los artistas, la aplicación ya compila correctamente y muestra su diseño general, interfaz y flujo de navegación.

1. Estructura general del proyecto

El desarrollo se ha realizado en Android Studio, utilizando Kotlin como lenguaje principal y XML para la construcción de las interfaces. La app mantiene el nombre original MusicFinder y sigue la idea base descrita en la primera wiki del proyecto: permitir que los usuarios busquen artistas musicales, consultar su biografía, discografía y eventos, además de marcar favoritos para una consulta rápida.

En este segundo avance se han creado y organizado las tres pantallas principales:

A. Pantalla de búsqueda (MainActivity) – donde el usuario puede ingresar el nombre del artista utilizando un SearchView.

B. Pantalla de detalles (ArtistDetailActivity) – en la que se mostrará la información detallada del artista, incluyendo fotografía, biografía y discografía.

C. Pantalla de favoritos (FavoritesActivity) – destinada a almacenar artistas marcados como favoritos para consultas posteriores.

Cada pantalla se diseñó con un layout independiente en XML, cuidando la organización de los elementos visuales y el estilo general de la aplicación.

2. Diseño visual y creación de layouts en XML

Durante esta fase se desarrollaron completamente los layouts de las tres actividades. Cada una incluye componentes esenciales que formarán parte del funcionamiento final de la app, como:

TextView para mostrar títulos y textos descriptivos.

SearchView para la búsqueda de artistas.

RecyclerView en la primera y tercera pantalla, donde se mostrarán resultados de búsqueda y la lista de favoritos.

ImageView en la pantalla de detalles, destinada a mostrar la fotografía del artista.

Botones con diseño personalizado para navegar entre las vistas: siguiente, regresar y agregar a favoritos.

También se aplicó una paleta de colores oscuros, acorde con la estética de aplicaciones musicales modernas. Los elementos fueron organizados usando ConstraintLayout, lo que permite adaptabilidad a distintas resoluciones de pantalla.

La app ya presenta una estructura sólida, con un diseño visual definido, botones posicionados correctamente, espacios delimitados para imágenes y textos, y secciones listas para ser llenadas cuando la información proveniente de las APIs sea implementada.

3. Implementación de navegación entre pantallas con Kotlin

Con los layouts completos, el siguiente paso fue programar la navegación entre las pantallas mediante Kotlin. Para ello se implementaron botones como:

- goToDetailsButton

- goToFavoritesButton

- backButton

Cada uno utiliza un setOnClickListener para detectar la interacción del usuario y activar los Intents que permiten moverse entre actividades. 

Gracias a esta configuración, la aplicación ya permite un flujo estable entre las tres pantallas, incluyendo regresar al menú anterior y avanzar al detalle del artista. Este comportamiento hace que la app sea funcional a nivel estructural, aunque todavía no se muestran datos reales provenientes de Internet.

4. Funcionamiento actual de la app

En su estado actual, MusicFinder compila sin errores, las pantallas cargan correctamente y la navegación es totalmente funcional. Los componentes esenciales ya se encuentran integrados:

- SearchView para ingresar el nombre de un artista.

- ImageView para cargar fotografías.

- RecyclerViews listos para mostrar listas.

- TextViews organizados para contener biografía, discografía y otros datos.

Botones operativos para avanzar y retroceder entre pantallas.

De esta manera, la aplicación ya se encuentra desarrollada aproximadamente en un 60–70%, quedando únicamente la parte de conexión a las APIs y algunos ajustes visuales menores.

5. Siguientes pasos: Integración de las APIs externas

El siguiente y último paso del proyecto será integrar las APIs seleccionadas, desde donde la aplicación obtendrá toda la información real de artistas:

- TheAudioDB.com

- MediaWiki API

- MusicBrainz API

Estas APIs permitirán obtener datos como:

- Fotos de artistas

- Biografías

- Discografías

- Enlaces oficiales

- Eventualmente fechas de presentaciones y eventos

Ya está decidido que la app consumirá los datos mediante solicitudes HTTP GET, utilizando Retrofit + Gson (o similar). Esta integración se realizará en la última fase del proyecto.

6. Conclusión del avance

Este segundo avance marca un progreso importante en el desarrollo de MusicFinder. La aplicación ya cuenta con:

- Los tres layouts principales creados.

- Un diseño visual funcional.

- Navegación completamente implementada en Kotlin mediante Intents.

- Componentes gráficos listos para conectarse a datos reales.

- Compilación y funcionamiento estable entre pantallas.

Lo que resta para la versión final es conectar las APIs externas, poblar la información real dentro de cada vista y realizar los ajustes finales de diseño.

Este avance demuestra una base sólida del proyecto y deja bien encaminado el tramo final del desarrollo.

<img width="1524" height="789" alt="image" src="https://github.com/user-attachments/assets/caed5877-f34f-4d52-b177-1f56b43fcfc0" />
<img width="1522" height="793" alt="image" src="https://github.com/user-attachments/assets/0dba209f-e086-4d21-949d-f5e4714e7827" />
<img width="1532" height="791" alt="image" src="https://github.com/user-attachments/assets/9e6501cc-db35-4990-b63f-fd71e213afb9" />


