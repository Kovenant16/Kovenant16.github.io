# 🏃 Guepardos Runners

Aplicación web para gestión de planes de entrenamiento personalizados para runners.

## 🚀 Características

- **Sistema de Login**: Autenticación de usuarios
- **Planes Personalizados**: Cada usuario tiene su propio plan de entrenamiento
- **Dashboard Interactivo**: Visualización clara de rutinas semanales
- **Diseño Moderno**: Interfaz atractiva y responsive

## 📦 Instalación

1. Instala las dependencias:
```bash
npm install
```

2. Inicia el servidor de desarrollo:
```bash
npm run dev
```

3. Abre tu navegador en `http://localhost:5173`

## 👤 Usuarios de Prueba

La aplicación incluye 3 usuarios dummy para probar:

| Email | Contraseña | Nivel |
|-------|------------|-------|
| juan@runner.com | 123456 | Principiante |
| maria@runner.com | 123456 | Intermedio |
| carlos@runner.com | 123456 | Avanzado |

## 🛠️ Tecnologías

- React 18
- React Router DOM
- Vite
- CSS3

## 📁 Estructura del Proyecto

```
guepardos/
├── src/
│   ├── components/
│   │   ├── Login.jsx
│   │   ├── Login.css
│   │   ├── Dashboard.jsx
│   │   └── Dashboard.css
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── data/
│   │   └── dummyData.js
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── package.json
├── vite.config.js
└── README.md
```

## 🎯 Próximos Pasos

- Conectar con backend real
- Agregar más funcionalidades (seguimiento de progreso, estadísticas)
- Implementar sistema de notificaciones
- Agregar más tipos de planes de entrenamiento

