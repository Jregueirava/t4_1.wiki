# Feedback — Alex Arias (UD4_Bar_Memoria)

**Evaluado por:** Jesús Regueira Vázquez  
**Fecha:** 2026-02-05  
**Repositorio evaluado:** https://github.com/alexariasfernandez/BarValdeorras.git 

---

## Punto 1: README.md (Índice y descripción del proyecto)
AÚN NO LO HIZO CUANDO LO REVISÉ EN LA HORA DE CLASE
### Lo que está bien

### Lo que se podría mejorar


## Punto 2: Documentación del código (dartdoc)

### Lo que está bien
- Las clases del **modelo** ("Producto", "ItemPedido", "Pedido") tienen comentarios /// claros que explican qué representa cada clase (producto del bar, ítem de pedido, pedido completo).
- En "Producto" se documenta el constructor y se sobrescriben "operator ==" y "hashCode" con comentarios que justifican su existencia (comparación de productos).
- En "ItemPedido" se documenta el "get total" y el "copyWith" para crear copias modificadas, lo cual es útil para ViewModels.
- En las **vistas** ("home_view.dart", "crear_pedido_screen.dart", "productos_screen.dart", "resumen_screen.dart") hay comentarios que indican claramente qué hace cada clase (vista principal, pantalla de creación, selección de productos, resumen).
- Los **ViewModels** ("home_viewmodel.dart", "crear_pedido_viewmodel.dart", "productos_viewmodel.dart") están bien comentados explicando su propósito (lógica de Home, lógica de creación de pedido, lógica de productos).

### Lo que se podría mejorar
- Algunos comentarios son descriptivos, pero podrían ser más **concretos** sobre la lógica de negocio. Por ejemplo, en "home_viewmodel.dart" explicar por qué se cargan pedidos iniciales o cómo se actualiza la lista al añadir un nuevo pedido.
- En "main.dart" hay comentarios, pero no explican la configuración del Provider (por ejemplo, por qué "ChangeNotifierProvider" para "HomeViewmodel").

## Punto 3: Usabilidad y accesibilidad (validaciones, tooltips, SnackBars)

### Lo que está bien

### Lo que se podría mejorar

## Punto 4: Manual de usuario (Wiki)
AÚN NO LO HIZO CUANDO LO REVISÉ EN LA HORA DE CLASE
### Lo que está bien

### Lo que se podría mejorar

## Punto 5: Guía de despliegue (Wiki)
AÚN NO LO HIZO CUANDO LO REVISÉ EN LA HORA DE CLASE
### Lo que está bien

### Lo que se podría mejorar


---

**Evaluado por:** Jesús Regueira Vázquez  
**Contacto:** [jesusregueiravazquez@gmail.com](mailto:jesusregueiravazquez@gmail.com)

---
**[Home](https://github.com/Jregueirava/t4_1/wiki#home)**