```markdown
# 🚀 Proyecto Node.js + Express + pnpm

Este proyecto es un ejemplo básico de servidor web usando **Node.js**, **Express** y **pnpm** como gestor de paquetes.  
Incluye una página HTML estática y una ruta API de prueba.

---

## 📂 Estructura del proyecto

```
node-web/
├── index.js              # Servidor Express
├── package.json          # Configuración del proyecto
├── public/               # Archivos estáticos
│   └── index.html
└── README.md             # Documentación
```

---

## 🛠️ Requisitos previos

- [Node.js](https://nodejs.org/) (v18 o superior recomendado)
- [pnpm](https://pnpm.io/) instalado globalmente:
  ```bash
  npm install -g pnpm
  ```
- Entorno Linux/WSL configurado (Ubuntu, Arch, etc.)

---

## 📦 Instalación

1. Clonar el repositorio:
   ```bash
   git clone <URL_DEL_REPO>
   cd node-web
   ```

2. Instalar dependencias:
   ```bash
   pnpm install
   ```

---

## ▶️ Ejecución

### Modo desarrollo (recarga automática con nodemon)
```bash
pnpm run dev
```

### Modo producción
```bash
pnpm start
```

El servidor estará disponible en:
```
http://localhost:3000
```

---

## 🌐 Rutas disponibles

- **Página principal:**  
  `GET /` → Muestra `public/index.html`

- **API de prueba:**  
  `GET /api/saludo` → Devuelve un JSON con un mensaje de bienvenida.

Ejemplo de respuesta:
```json
{
  "mensaje": "¡Hola, Gloria! Tu servidor Node.js con pnpm está funcionando 🚀"
}
```

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia MIT.  
Puedes usarlo, modificarlo y distribuirlo libremente.

---

✍️ **Autor:** Gloria  
💡 *Proyecto de prueba para entorno Node.js + Express + pnpm*
```
