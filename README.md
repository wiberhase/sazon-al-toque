# <img src="docs/logo.webp" alt="" height="36"> Sazón al Toque

![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=flat&logo=ionic&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=black)

App móvil de pedidos de comida: *“La comida que te gusta, directo a tu puerta”*. Tiene un flujo para **clientes** (catálogo, carrito, pedido e historial) y otro para **vendedores** (menú y pedidos recibidos). Hecha con **Ionic + Angular** y empaquetada para Android con **Capacitor**.

## Flujo de la app

```mermaid
flowchart TD
  B["Bienvenida"] --> C["Cliente"]
  B --> V["Vendedor"]
  C --> C1["Registro y perfil"]
  C --> C2["Catálogo por categoría"]
  C2 --> C3["Carrito"] --> C4["Confirmar pedido"] --> C5["Historial de pedidos"]
  V --> V1["Gestión del menú"]
  V --> V2["Pedidos recibidos"]
```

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
