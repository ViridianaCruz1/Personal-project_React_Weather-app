# ☁️ Classy Weather

## 🧠 Descripción

**Classy Weather** es una aplicación desarrollada en **React** utilizando **componentes de clase**, cuyo objetivo es mostrar el pronóstico del clima de cualquier ciudad del mundo mediante la **API de Open-Meteo**.  
El proyecto destaca por su manejo del ciclo de vida de los componentes, el uso de `state` y la integración de peticiones asincrónicas con `async/await`.

---

## ⚙️ Tecnologías Utilizadas

- React.js (componentes de clase)
- JavaScript (ES6+)
- Open-Meteo API
- HTML5 + CSS3
- Local Storage

---

## 🌦️ Funcionamiento

1. El usuario escribe una ciudad.
2. Se consulta la **API de geocodificación de Open-Meteo** para obtener coordenadas.
3. Luego se solicita el pronóstico del clima (temperaturas mínimas y máximas, código meteorológico).
4. Los resultados se muestran junto con un ícono representativo del clima y la bandera del país.
5. La última búsqueda se guarda automáticamente en `localStorage`.

---

## 🧩 Componentes Principales

- **App** → Componente principal que gestiona estados y peticiones.
- **Input** → Campo de búsqueda para ingresar la ciudad.
- **Weather** → Muestra el pronóstico completo.
- **Day** → Renderiza cada día con su respectivo ícono y temperatura.

---

## 🚀 Ejecución

```bash
git clone <URL-del-repositorio>
npm install
npm run dev
```

Luego abre [http://localhost:5173](http://localhost:5173) en tu navegador.

---

## 📃 Licencia

Proyecto distribuido bajo la **Licencia MIT** para uso libre con fines personales o académicos.

---

## ✍️ Autor

Desarrollado con fines educativos para ilustrar el uso de **componentes de clase en React** y la integración de **APIs externas**.
