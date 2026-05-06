# Cursor Rules — Relatos de Papel Frontend

## Objetivo del proyecto
Desarrollar el frontend de la aplicación web "Relatos de Papel" usando React + Vite + React Router DOM, aplicando buenas prácticas de arquitectura frontend, componentes reutilizables y manejo de estado global con Context API.

La aplicación debe cumplir con:

- Componentes funcionales en React.
- Uso de JSX.
- Uso de hooks: useState, useEffect y useContext.
- Implementación de un custom hook.
- React Router V6.
- Diseño responsive.
- Código limpio y modular.
- Preparación para despliegue en Vercel.

---

# Stack tecnológico obligatorio

- React
- Vite
- JavaScript ES6+
- React Router DOM V6
- CSS puro organizado
- Context API
- LocalStorage

NO usar:

- Redux
- TypeScript
- Firebase
- TailwindCSS
- Bootstrap
- jQuery
- APIs reales
- Backend real

---

# Arquitectura del proyecto

Mantener SIEMPRE esta estructura:

```txt
src/
│
├── assets/
│   ├── images/
│   └── icons/
│
├── components/
│   ├── layout/
│   ├── ui/
│   ├── books/
│   ├── cart/
│   └── user/
│
├── context/
│   ├── AuthContext.jsx
│   └── CartContext.jsx
│
├── hooks/
│   └── useLocalStorage.js
│
├── layouts/
│   └── MainLayout.jsx
│
├── mocks/
│   ├── books.js
│   ├── users.js
│   └── orders.js
│
├── pages/
│   ├── LandingPage.jsx
│   ├── LoginPage.jsx
│   ├── HomePage.jsx
│   ├── BookPage.jsx
│   ├── CheckoutPage.jsx
│   └── ProfilePage.jsx
│
├── routes/
│   └── AppRouter.jsx
│
├── styles/
│   ├── global.css
│   ├── variables.css
│   └── responsive.css
│
├── App.jsx
└── main.jsx
```

---

# Convenciones de desarrollo

## Componentes React

- Todos los componentes deben ser funcionales.
- Usar arrow functions.
- Cada componente debe tener una única responsabilidad.
- Evitar componentes gigantes.
- Separar lógica y presentación.
- Usar props correctamente.
- Evitar prop drilling innecesario.

Ejemplo:

```jsx
const BookCard = ({ title, author, image, price }) => {
  return (
    <div>
      <img src={image} alt={title} />
      <h3>{title}</h3>
      <p>{author}</p>
      <span>${price}</span>
    </div>
  );
};

export default BookCard;
```

---

# Hooks obligatorios

## useState

Usar para:

- formularios
- búsqueda
- filtros
- drawer carrito
- estados locales

## useEffect

Usar para:

- carga de datos mock
- persistencia localStorage
- sincronización de estado

## useContext

Usar obligatoriamente:

- AuthContext
- CartContext

---

# Custom Hook obligatorio

Implementar:

```txt
useLocalStorage.js
```

Responsabilidades:

- Persistir carrito.
- Persistir sesión.
- Reutilización de lógica.

Ejemplo esperado:

```js
const [cart, setCart] = useLocalStorage("cart", []);
```

---

# React Router

Usar React Router DOM V6.

Rutas obligatorias:

```txt
/
/login
/home
/book/:id
/checkout
/profile
```

Implementar Protected Routes para:

```txt
/profile
/checkout
```

---

# Context API

## AuthContext

Debe manejar:

- user
- login()
- logout()
- isAuthenticated

## CartContext

Debe manejar:

- cartItems
- addToCart()
- removeFromCart()
- clearCart()
- total

---

# Reglas visuales

## Estilo visual

La aplicación debe verse como:

```txt
Librería digital premium moderna
```

Inspiración:

- Kindle
- Goodreads
- Barnes & Noble
- Medium

---

# Paleta de colores

```css
--background: #F5EFE6;
--primary: #4E342E;
--secondary: #D4A373;
--text: #1E1E1E;
--white: #FFFFFF;
```

---

# Tipografías

Títulos:

```txt
Playfair Display
```

Contenido:

```txt
Inter
```

---

# Diseño UI

La interfaz debe ser:

- elegante
- minimalista
- limpia
- moderna
- responsive
- accesible

Evitar:

- colores saturados
- exceso de sombras
- interfaces recargadas
- diseños administrativos

---

# Responsive Design

Implementar:

## Desktop

- Grid 4 columnas.

## Tablet

- Grid 2 columnas.

## Mobile

- Grid 1 columna.
- Navbar hamburguesa.
- Drawer carrito responsive.

---

# Componentes obligatorios

El proyecto debe incluir mínimo:

```txt
Navbar
Footer
BookCard
BookGrid
SearchBar
CartDrawer
CartItem
LoginForm
ProfileCard
OrderHistory
ProtectedRoute
HeroSection
CheckoutSummary
```

---

# Reglas de páginas

## LandingPage

Debe incluir:

- Hero section
- Libros destacados
- Beneficios
- CTA principal

## LoginPage

Debe incluir:

- formulario login
- validación básica
- redirección al perfil

## HomePage

Debe incluir:

- barra búsqueda
- grid libros
- filtros visuales
- carrito visible

## BookPage

Debe incluir:

- detalle completo libro
- botón agregar carrito
- reseñas mock

## CheckoutPage

Debe incluir:

- resumen compra
- total
- botón confirmar

Al confirmar:

1. Mostrar alert.
2. Vaciar carrito.
3. Redirigir a Home.

## ProfilePage

Debe incluir:

- datos usuario
- últimos pedidos

---

# Reglas de código

## Naming

Usar PascalCase:

```txt
BookCard.jsx
CartDrawer.jsx
ProfilePage.jsx
```

Variables:

```js
const cartItems = [];
const filteredBooks = [];
```

---

# CSS

- Evitar CSS inline.
- Mantener CSS organizado.
- Usar variables CSS.
- Reutilizar clases.
- Mantener consistencia visual.

---

# Datos Mock

Generar mínimo:

- 20 libros.
- 1 usuario mock.
- 5 pedidos mock.

Cada libro debe contener:

```js
{
  id,
  title,
  author,
  description,
  price,
  image,
  category,
  stock,
  rating
}
```

---

# Reglas UX

- Navegación intuitiva.
- Botones claros.
- Feedback visual.
- Hover states.
- Transiciones suaves.
- Carrito accesible.

---

# Reglas de calidad

Siempre:

- Código limpio.
- Componentes reutilizables.
- Funciones pequeñas.
- Evitar duplicación.
- Mantener consistencia.
- Mantener separación de responsabilidades.

---

# Objetivo académico

El proyecto debe demostrar:

- dominio de React
- arquitectura frontend
- uso de hooks
- Context API
- React Router
- componentes reutilizables
- diseño responsive
- organización profesional

---

# Reglas para IA dentro de Cursor

Cuando generes código:

- Priorizar simplicidad.
- Mantener estructura modular.
- No sobreingenierizar.
- Explicar componentes complejos.
- Generar código limpio y comentado.
- Mantener coherencia visual.

---

# Prioridades de desarrollo

Orden recomendado:

1. Configuración Vite.
2. Router.
3. Context API.
4. Layout global.
5. Mocks.
6. Componentes base.
7. Páginas.
8. Responsive.
9. Persistencia localStorage.
10. Deploy Vercel.

---

# Resultado esperado

El frontend final debe verse como una aplicación profesional moderna de venta de libros digitales y físicos, construida completamente con React y enfocada en buenas prácticas de desarrollo frontend.

