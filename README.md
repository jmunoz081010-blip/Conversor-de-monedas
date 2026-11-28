# 💱 Conversor de Monedas CLI en Python

¡Bienvenido a mi primer gran proyecto de programación en Python! Se trata de una herramienta de línea de comandos (CLI) interactiva diseñada para realizar conversiones precisas entre múltiples divisas, tanto utilizando tasas de cambio en tiempo real como en modo offline.

## ✨ Características Principales

- **🌐 Tasas en Tiempo Real:** Se conecta a una API externa (`Open Exchange Rates`) para obtener cotizaciones actualizadas.
- **🔌 Modo Offline Inteligente:** Si no hay conexión a Internet o decides no instalar dependencias externas, el programa utiliza automáticamente un diccionario de respaldo con tasas locales.
- **⚙️ Gestión de Comisiones:** Permite calcular de forma opcional el costo de comisiones porcentuales sobre la conversión final.
- **📜 Historial Persistente:** Guarda un registro detallado de cada operación realizada junto con el estado de la conexión en un archivo `historial.txt`.
- **🛡️ Validación de Errores:** Control robusto de entradas de usuario para evitar cierres inesperados por datos incorrectos (letras en lugar de números, opciones inválidas, etc.).
- **🎨 Interfaz Amigable:** Mensajes formateados con colores en consola para una mejor experiencia visual.

---

## 🚀 Tecnologías y Librerías Utilizadas

- **Python 3.x**
- `requests` (para peticiones HTTP a la API de divisas)
- Librerías nativas de Python: `os`, `sys`, `subprocess`, `importlib`

---

## 📥 Instalación y Uso

## 📥 Instalación y Uso

1. **Descarga el proyecto directamente en tu Escritorio:**
   * **En Windows (PowerShell o CMD):**
     ```bash
     cd "$env:USERPROFILE\Desktop"
     git clone [https://github.com/jmunoz081010-blip/Conversor-de-monedas.git](https://github.com/jmunoz081010-blip/Conversor-de-monedas.git)
     cd Conversor-de-monedas
     ```
   * **En Mac o Linux:**
     ```bash
     cd ~/Desktop
     git clone [https://github.com/jmunoz081010-blip/Conversor-de-monedas.git](https://github.com/jmunoz081010-blip/Conversor-de-monedas.git)
     cd Conversor-de-monedas
     ```

2. **Ejecuta el programa:**
   ```bash
   py Conversor.py
