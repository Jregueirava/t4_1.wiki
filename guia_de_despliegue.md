# Guía de despliegue — Bar MVVM

**Versión:** 1.0.0  
**Fecha:** 2026-02-04  
**Desarrollado por:** Jesús Regueira Vázquez  
**Contacto:** [jesusregueiravazquez@gmail.com](mailto:jesusregueiravazquez@gmail.com)

---
# COMO DESPLEGAMOS NOSOTROS EN VERCEL (Como en la app de BiciCoruña)
# Despliegue en Vercel (Flutter Web) — Bar MVVM

Este documento explica cómo desplegar la versión **Web** de la app Flutter en **Vercel**, igual que hicimos con BiciCoruña: conectar el repo, compilar con `flutter build web` y publicar el contenido de `build/web/`. Flutter indica que el build web se genera en `build/web/`.

---

## 0) Requisitos
- Proyecto Flutter con soporte Web habilitado.
- Repo en GitHub (público o privado).
- Cuenta en Vercel.

---

## 1) Comprobación local (antes de subir a Vercel)

### 1.1 Ver que Flutter está OK
```bash
flutter doctor
```

### 1.2 Dependencias
```bash
flutter pub get
```

### 1.3 Generar build web (release)
```bash
flutter build web
```

### 1.4 Comprobar la carpeta de salida
Debe existir:
* `build/web/`

(Es la carpeta que Vercel servirá como web estática.)

### 1.5 Probar el build en local (servidor simple)
Desde la carpeta del proyecto:
```bash
python -m http.server 8000
```

Abre:
* http://localhost:8000

Si ves tu app funcionando aquí, es buena señal para Vercel.

---

## 2) Despliegue en Vercel (importando desde GitHub)

### 2.1 Crear proyecto en Vercel
1. Entra en Vercel Dashboard.
2. Add New… → Project
3. Importa tu repositorio de GitHub.

### 2.2 Configurar Build & Output
En la configuración del proyecto (Build & Development Settings):

* **Framework Preset:** `Other`
* **Build Command:**
```bash
flutter build web
```
* **Output Directory:** `build/web`

Con esto, Vercel construye el proyecto y publica la carpeta `build/web/`.

### 2.3 Deploy
Pulsa **Deploy** y espera a que termine el proceso.

### 2.4 Comprobación final (URL)
Vercel te dará una URL tipo:
* `https://tu-proyecto.vercel.app`

Comprueba:
* La Home carga sin errores.
* Navegas por la app sin pantallas en blanco.
* Funciona el flujo: crear pedido → seleccionar productos → resumen.





# OTRAS OPCIONES DE DESPLIEGUE
## 0) Preparación (comandos de comprobación)
 Ejecuta estos comandos desde la carpeta del proyecto (donde está `pubspec.yaml`).

### 0.1 Comprobar que Flutter está bien instalado
```bash
flutter doctor
```

### 0.2 Descargar dependencias
```bash
flutter pub get
```

### 0.3 (Recomendado) Limpiar antes de generar builds de entrega
```bash
flutter clean
flutter pub get
```

---

## 1) Android (APK y AAB)

### 1.1 Generar App Bundle (AAB) — recomendado para Google Play
```bash
flutter build appbundle
```

**Salida generada (AAB):**
* `build/app/outputs/bundle/release/app.aab`

### 1.2 Generar APK release (instalación manual)
```bash
flutter build apk --release
```

**Salida generada (APK):**
* `build/app/outputs/flutter-apk/app-release.apk`

### 1.3 Generar APK por arquitecturas (más ligero)
```bash
flutter build apk --split-per-abi
```

**Salidas generadas:**
* `build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk`
* `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk`
* `build/app/outputs/flutter-apk/app-x86_64-release.apk`

### 1.4 Comprobación en móvil (USB)
1. Conecta el móvil por USB y activa la depuración.
2. Ejecuta:
```bash
flutter install
```

---

## 2) Web (build + comprobación en local + despliegue)

### 2.1 Generar build web (release)
```bash
flutter build web
```

**Salida generada:**
* `build/web/`

### 2.2 Comprobar la build release en local (terminal)
Sirve la carpeta `build/web/` con un servidor local.

Ejemplo con Python:
```bash
python -m http.server 8000
```

Después abre en el navegador:
* `http://localhost:8000`

**Importante:** esto comprueba la versión release real (no la de debug).

### 2.3 Despliegue (subida a hosting)
Cuando la build esté validada, sube el contenido de `build/web/` a un hosting estático (por ejemplo Firebase Hosting u otro servicio equivalente).

---

## 3) Desktop (Windows / macOS / Linux)

**Nota:**
* Los builds de escritorio se generan con `flutter build <plataforma>`.
* Los archivos quedan dentro de la carpeta `build/` del proyecto (en subcarpetas).
* En la entrega, lo importante es indicar el comando y comprobar que el ejecutable se genera y abre.

### 3.1 Windows (release)
**Comando:**
```bash
flutter build windows --release
```

**Comprobación:**
* Abre la carpeta `build/` y localiza la salida de Windows en modo Release.
* Ejecuta el `.exe` desde esa carpeta (la app debe abrir y funcionar).

### 3.2 macOS (release)
**Comando:**
```bash
flutter build macos --release
```

**Comprobación:**
* Abre la carpeta `build/` y comprueba que se generó el producto Release.
* Ejecuta la app generada en macOS.

### 3.3 Linux (release)
**Comando:**
```bash
flutter build linux --release
```

**Comprobación:**
* Abre la carpeta `build/` y comprueba que existe el bundle release.
* Ejecuta el binario desde el bundle (la app debe abrir y funcionar).

---

## 4) Checklist final de verificación (lo que debe funcionar)

Antes de dar por "desplegada" la app, comprobar:

* Abre Home y aparece la lista de pedidos.
* Se puede pulsar Nuevo pedido y entrar a crear.
* Validación: no deja avanzar si "Mesa o nombre" está vacío o si no hay productos.
* Selección de productos: + y - funcionan; Confirmar devuelve productos al pedido.
* Resumen: muestra listado y total correcto.
* Botón Volver/Cancelar regresa sin errores.

---

## 5) Problemas comunes (solución rápida)

### 5.1 Fallos raros de build o dependencias
```bash
flutter clean
flutter pub get
flutter build 
```

### 5.2 Web en blanco
* Sirve `build/web/` con un servidor (por ejemplo `python -m http.server`) y abre `http://localhost:8000`.
* No abras el `index.html` con doble clic.

---
**[Home](https://github.com/Jregueirava/t4_1/wiki#home)**