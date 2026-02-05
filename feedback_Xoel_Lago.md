# Feedback — Xoel Laago (UD4_Bar_Memoria)

**Evaluado por:** Jesús Regueira Vázquez  
**Fecha:** 2026-02-05  
**Repositorio evaluado:** https://github.com/xoellaago0/UD4_Bar_Memoria  

---

## Punto 1. README y visión general del proyecto

### Lo que está bien
- El README indica de forma sencilla el objetivo de la app: gestionar pedidos de un bar con Flutter y Dart.
- Enumera las tecnologías usadas y lista las funcionalidades principales (creación de pedidos, gestión de productos, resumen).

### Lo que se podría mejorar
- Falta un pequeño **esquema de pantallas** (Home, Crear pedido, Seleccionar productos, Resumen) para entender el flujo sin abrir el código.

Ej:
- Home → lista de pedidos.
- Crear pedido → introducir nombre y añadir productos.
- Seleccionar productos → elegir cantidades.
- Resumen → ver detalle y total.

## Punto 2: Documentación del código (dartdoc)

### Lo que está bien
- En las clases principales (Producto, Pedido, Home, Creacionpedido, Seleccionpro, Resumen, etc) tienen comentarios explicando qué representa cada clase (pantalla principal, pantalla selección, lógica de creación de pedido, etc.)
- En los ViewModels se explica la intención de los métodos: ej, en Seleccionproductoviewmodel se indica métodos como incrementar, disminuir, confirmarSeleccion, con  los comentarios que aclaran sus funciones.

### Lo que se podría mejorar
- Muchos comentarios están puestos con // en vez de ///, por lo que no se  hace bien la integración con dartdoc.
- No se genero la carpeta docs/api con la documentación HTML.
- En algunos casos se documenta solo la clase pero no la propiedad o método público.

## Punto 3: Usabilidad y accesibilidad (validaciones, tooltips, SnackBars)
### Lo que está bien
- En la pantalla de selección de productos "SeleccionPro.dart" usa Tooltp en los botones de incrementar y disminuir cantidad, lo que mejora la usabilidad y ayuda a entender los iconos.
- En "Home.dart" también usa un Tooltip cuando la lista está vacía, indicando que no hay pedidos realizados.
- Hace uso de SnackBar para informar a los usuarios, cuando se seleccionan productos correctamente, cuando se guarda un pedido, cuando se cancela la creación del pedido y cuando no se han introducido mesa y productos y se intenta guardar o ver el resumen.

### Lo que se podría mejorar
- Los mensajes de error se podrían poner algo más concretos y consistentes.
- En el campo de texto "nombre del pedido" en CreacionPedido.dart está como TexField, sin Form ni validator, lo que hace que la validación sea a mano dentro de guardarPedido/resumen.

## Punto 4: Manual de usuario (Wiki)

### Lo que está bien
- La **portada** incluye todos los datos mínimos: versión (1.0), fecha, nombre del desarrollador (Xoel) y correo de contacto. Además, desde la portada se ofrece un enlace a la siguiente página del manual.
- La página **Índice** enlaza claramente a todas las secciones importantes del manual: Explicación, Funciones principales, Preguntas frecuentes y Contacto y soporte. También incluye enlaces de navegación “Inicio / Siguiente”, lo que hace más fácil moverse entre páginas.
- En **Explicación** describes de forma clara qué es la app (“Bar App”), las plataformas soportadas (Android y Web) y el hecho de que funciona de forma local, sin Internet. Es breve pero da una buena idea general.
- En **Funciones principales** detallas las acciones clave de la app: gestión de pedidos (crear pedido, validaciones, SnackBars), visualización de pedidos (listado y detalles) y uso de tooltips. Esto conecta muy bien con lo que realmente hace tu código.
- La página de **Preguntas frecuentes** incluye varias preguntas útiles (conexión a Internet, modificar pedidos, qué ocurre si no se seleccionan productos, plataformas soportadas). Las respuestas son breves y claras.
- En **Contacto y soporte** das un correo, un horario de atención y dejas claro que sirve para dudas o incidencias.

### Lo que se podría mejorar
- La sección de **Explicación** es muy corta. Explica qué es la app, pero no entra en detalle sobre las pantallas concretas (Home, Crear pedido, Seleccionar productos, Resumen) ni cómo se usa cada una paso a paso.
- En **Funciones principales** describes bien las funcionalidades, pero podrías añadir un ejemplo práctico: por ejemplo, explicar un caso de uso concreto (crear un pedido para “Mesa 3” con ciertos productos).
- Un par de capturas de las pantallas clave (Home, Crear pedido, Seleccionar productos, Resumen) ayudarían mucho a los usuarios.
- En **Preguntas frecuentes** podrías añadir alguna pregunta adicional sobre errores típicos, por ejemplo: “¿Por qué no puedo ver el resumen si ya he seleccionado productos?” o “¿Qué ocurre si cierro la app sin guardar?”.

## Punto 5. Guía de despliegue (Wiki)

### Lo que está bien
- Has creado una página **Guía de despliegue** en la Wiki, lo que cumple exactamente lo que pide el enunciado (fichero `guia_de_despliegue.md`).
- La estructura es muy clara y profesional: **Introducción**, **Requisitos previos**, **Despliegue local**, **Android APK**, **Web**, **Verificación** y **Problemas comunes**, con enlaces internos (`#sección`) que facilitan la navegación.
- Incluyes **comandos concretos** para cada paso:
  - `flutter doctor` para verificar el entorno.
  - `flutter pub get` para dependencias.
  - `flutter build apk` para Android (con la ruta exacta del APK).
  - `flutter build web` para Web (con la carpeta de salida).
  - `flutter run -d chrome` para probar en navegador.
  - `git clone` para clonar el repo.
- Cubres **múltiples plataformas**: local (Windows/Linux/macOS), Android (APK), Web (GitHub Pages).
- La sección **Verificación del despliegue** incluye una checklist práctica (iniciar app, navegar funciones, revisar errores).
- En **Problemas comunes** das soluciones rápidas para los fallos más típicos.
- Terminas con un apartado **Soporte** con correo de contacto, coherente con el manual de usuario.

### Lo que se podría mejorar
- En **Despliegue local** hablas de `flutter run` para emulador/dispositivo Android, pero no mencionas explícitamente `flutter build` para **Desktop** (Windows/Linux/macOS). El enunciado pide “las diferentes plataformas”, así que estaría bien incluir:
  ```bash
  flutter build windows --release
  flutter



---

**Evaluado por:** Jesús Regueira Vázquez  
**Contacto:** [jesusregueiravazquez@gmail.com](mailto:jesusregueiravazquez@gmail.com)

---
**[Home](https://github.com/Jregueirava/t4_1/wiki#home)**
