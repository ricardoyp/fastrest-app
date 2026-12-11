# 🍽️ FastRestaurant

App móvil para pedir en un restaurante sin esperar al camarero. El cliente escanea el código QR de su mesa, elige platos de la carta, aplica promociones y envía la comanda desde su móvil. El restaurante gestiona la carta y las promociones desde un panel de administración dentro de la misma app.

Proyecto final del bootcamp de desarrollo web, hecho con **React Native**, **Expo** y **Firebase**.

<p>
  <img width="300" src="https://github.com/ricardoyp/FinalProject-FastRest/assets/145460649/a145c90e-a738-4429-a69a-6cd0082f7097" alt="Captura del modo cliente">
  <img width="300" src="https://github.com/ricardoyp/FinalProject-FastRest/assets/145460649/8b5645f7-77df-4d7f-b12f-803cc8fba8c5" alt="Captura del modo administrador">
</p>

---

## ✨ Funcionalidades

### Modo cliente
- **Mesa por QR:** escanea el código de la mesa con la cámara para asociar los pedidos a ella.
- **Carta por secciones:** entrantes, principales, postres y bebidas, con foto, descripción y precio.
- **Carrito:** añade y quita platos, y aplica las promociones disponibles.
- **Historial y tickets:** consulta pedidos anteriores y genera el ticket de cada uno en PDF para compartirlo.
- **Cuenta de usuario:** registro e inicio de sesión con correo y contraseña.

### Modo administrador
- **Gestión de la carta:** crea, edita y elimina platos (nombre, descripción, precio e imagen).
- **Promociones:** crea ofertas que los clientes pueden aplicar a su pedido.
- **Cuentas de administrador:** se crean con un código de registro propio del restaurante.

> El pago todavía no está integrado: la comanda se envía sin cobro.

---

## 🛠️ Tecnologías

| Área | Herramientas |
|---|---|
| App | React Native 0.72 · Expo SDK 49 · React Navigation (pestañas y pilas) |
| Interfaz | Tamagui · Lucide Icons |
| Datos | Firebase Authentication · Cloud Firestore · Firebase Storage |
| Estado | TanStack React Query · React Context (sesión y carrito) |
| Funciones nativas | expo-barcode-scanner (QR) · expo-image-picker · expo-print y expo-sharing (tickets PDF) |

## 📁 Estructura

```
├── App.js            # Navegación: login, pestañas y pantallas
├── API/              # Lecturas y escrituras en Firestore
├── screens/          # Pantallas de cliente y de administrador
├── components/       # Tarjetas de plato, carrito, promociones…
├── context/          # Sesión del usuario y carrito
├── config/           # Inicialización de Firebase y React Query
├── menu.js           # Carta de ejemplo para cargar en Firestore
└── public/images/    # Fotos de platos y códigos QR de prueba
```

---

## 🚀 Ejecutarlo en local

Necesitas [Node.js](https://nodejs.org/), una cuenta de [Firebase](https://firebase.google.com/) y la app **Expo Go** en tu móvil.

**1. Clona el repositorio e instala las dependencias**

```bash
git clone https://github.com/ricardoyp/fastrest-app.git
cd fastrest-app
npm install
```

**2. Configura Firebase**

En la consola de Firebase, crea un proyecto y activa:
- **Firestore Database**
- **Authentication**, con el método *correo electrónico y contraseña*
- **Storage**

**3. Crea un archivo `.env` en la raíz** con las credenciales de tu proyecto:

```
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
EXPO_PUBLIC_FIREBASE_MEASUREMENT_ID=

# Código que se pedirá al registrar cuentas de administrador
EXPO_PUBLIC_ADMIN_CODE=
```

**4. Arranca la app**

```bash
npm start
```

Escanea el QR que aparece en la terminal con Expo Go.

**5. Prepara la carta**

Regístrate como administrador con el código que pusiste en `EXPO_PUBLIC_ADMIN_CODE` y añade platos desde el panel. Sin platos en la carta, los clientes no tienen nada que pedir. En `public/images/qr/` hay códigos QR de mesas para probar el escaneo.

---

Hecho por [Ricardo Yáñez](https://github.com/ricardoyp).
