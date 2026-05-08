# Nova Beauty

Aplicación móvil desarrollada en Flutter para la gestión de citas en un salón de belleza.  
Permite reservar servicios, administrar horarios, visualizar la ubicación del negocio y personalizar el perfil del usuario.

---

# ✨ Funciones principales

- Inicio de sesión visual
- Autenticación biométrica con huella
- Perfil de usuario editable
- Reservación de citas
- Horarios bloqueados automáticamente
- Selección de fecha y hora
- Catálogo de servicios
- Mapa con ubicación del negocio
- Ubicación actual del usuario
- Reseñas con imágenes
- Selección de foto desde galería
- Interfaz moderna y aesthetic
- Diseño responsive para teléfono

---

# 💅 Servicios disponibles

- Uñas
- Maquillaje
- Peinado
- Corte de cabello
- Tinte
- Depilación

---

# 🛠 Tecnologías utilizadas

- Flutter
- Dart
- Material Design
- flutter_map
- geolocator
- local_auth
- image_picker
- google_fonts
- provider

---

# 📦 Dependencias utilizadas

```yaml
dependencies:
  flutter:
    sdk: flutter

  provider: ^6.0.0
  flutter_map: ^6.1.0
  latlong2: ^0.9.0
  geolocator: ^10.1.0
  local_auth: ^2.1.0
  image_picker: ^1.0.0
  google_fonts: ^6.0.0
```

---

# 📁 Estructura del proyecto

```txt
lib/
│
├── main.dart
│
├── screens/
│   ├── login_screen.dart
│   ├── home_screen.dart
│   ├── profile_screen.dart
│   ├── map_screen.dart
│   └── reviews_screen.dart
│
├── services/
│   └── auth_service.dart
│
├── providers/
│   └── client_provider.dart
│
├── models/
│   └── client_model.dart
│
└── widgets/
    └── client_card.dart
```

---

# 🚀 Cómo ejecutar el proyecto

## 1. Clonar repositorio

```bash
git clone https://github.com/Kyum127/ToDo-List.git
```

---

## 2. Entrar a la carpeta

```bash
cd ToDo-List
```

---

## 3. Instalar dependencias

```bash
flutter pub get
```

---

## 4. Ejecutar la aplicación

```bash
flutter run
```

---

# 📅 Características del sistema de citas

- El negocio abre de 9:00 AM a 8:00 PM
- Cada cita dura 1 hora
- No se pueden repetir horarios ocupados
- Se puede seleccionar fecha disponible
- Se puede agregar una imagen de referencia

---

# 🎨 Diseño de interfaz

La aplicación utiliza una estética moderna con:

- Tema oscuro elegante
- Colores rosa, morado y negro
- Tarjetas con gradientes
- Bordes redondeados
- Animaciones suaves
- Diseño enfocado en experiencia móvil

---

# 👩‍💻 Autor

Desarrollado por Monserrath León García usando Flutter.
