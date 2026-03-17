# Tic-Tac-Toe con React

Juego de Tres en Raya construido con React, basado en el tutorial oficial de [react.dev](https://react.dev/learn/tutorial-tic-tac-toe).

## ¿Qué incluye?

- Tablero 3×3 interactivo
- Turnos alternados entre **X** y **O**
- Detección automática de ganador (con casillas resaltadas)
- Detección de empate
- Historial de movimientos para viajar en el tiempo

## Requisitos

- [Node.js](https://nodejs.org/) versión 14 o superior
- npm (viene incluido con Node.js)

## Cómo correrlo

1. Clona o descarga este proyecto
2. Abre la carpeta en tu terminal
3. Instala las dependencias:

```bash
npm install
```

4. Inicia el servidor de desarrollo:

```bash
npm start
```

5. Abre tu navegador en [http://localhost:3000](http://localhost:3000)

## Estructura del proyecto

```
Totito/
├── public/
│   └── index.html        # HTML principal
├── src/
│   ├── App.js            # Lógica y componentes del juego
│   ├── index.js          # Punto de entrada de React
│   └── index.css         # Estilos
└── package.json          # Dependencias
```

## Componentes

- **`Square`** — un botón individual del tablero
- **`Board`** — el tablero 3×3, maneja los clics y muestra el estado
- **`Game`** — componente principal, maneja el historial de movimientos

## Conceptos de React que se practican

- Componentes y props
- Estado con `useState`
- Lifting state up (elevar el estado)
- Listas y keys
- Renderizado condicional
- Inmutabilidad del estado

## Basado en

Tutorial oficial de React → https://react.dev/learn/tutorial-tic-tac-toe

## Video 
https://youtu.be/8aUQRolQnwI  
