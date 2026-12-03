# Sazón al Toque

App móvil de pedidos de comida: *“La comida que te gusta, directo a tu puerta”*. Tiene un flujo para **clientes** (catálogo, carrito, pedido e historial) y otro para **vendedores** (menú y pedidos recibidos). Hecha con **Ionic + Angular** y empaquetada para Android con **Capacitor**.

## Funciones

**Cliente**
- Registro y perfil
- Catálogo de platillos por categoría (hamburguesas, tacos, pizza…)
- Carrito y confirmación del pedido
- Historial de pedidos

**Vendedor**
- Gestión del menú
- Consulta de pedidos recibidos

## Tecnologías

- Ionic 9 + Angular 22 (componentes standalone)
- TypeScript, SCSS
- Capacitor (Android)
- Pruebas: Vitest (unitarias) y Playwright (e2e)

## Estructura

```
src/app/pages/bienvenida   Pantalla de inicio
src/app/pages/cliente      Registro, perfil, carrito, pedido e historial
src/app/pages/vendedor     Menú y pedidos del vendedor
src/app/data               Datos de los platillos
api/comidas.json           Catálogo de ejemplo
android/                   Proyecto nativo de Android
```

## Cómo ejecutarlo

```bash
npm install
npx ionic serve            # versión web en el navegador
npx cap sync android
npx cap open android       # abre el proyecto en Android Studio
```

## Autor

**José Francisco Torres Blanquel** · Estudiante de Ingeniería en TI (UPVT) · [Portafolio](https://wiberhase.github.io) · [LinkedIn](https://www.linkedin.com/in/josefranciscotorresblanquel/)
