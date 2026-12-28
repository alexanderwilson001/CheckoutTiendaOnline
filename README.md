# Checkout Tienda Online 🛒

Aplicación de escritorio que simula la selección del **método de pago** en una tienda en línea.
Hecha con **Java Swing** en NetBeans.

![Java](https://img.shields.io/badge/Java-Swing-orange)
![NetBeans](https://img.shields.io/badge/IDE-NetBeans-blue)
![License](https://img.shields.io/badge/license-MIT-green)

<!-- Agrega aquí una captura de pantalla de la app:
![Captura](docs/captura.png) -->

## ✨ Características

- Cuatro métodos de pago: crédito, débito, transferencia bancaria y efectivo contra entrega.
- Los métodos son **excluyentes** (`ButtonGroup`): solo se puede elegir uno.
- La **comisión** y la etiqueta del dato solicitado cambian según el método.
- **Tarjeta de crédito** seleccionada al abrir la ventana.
- Botón **Continuar** que confirma la selección.

## ✅ Reglas y comportamiento

| Método de pago | Comisión | Dato solicitado |
|---|---|---|
| Tarjeta de crédito | 3 % | Número de tarjeta |
| Tarjeta de débito | 1 % | Número de tarjeta |
| Transferencia bancaria | 0 % | Banco |
| Efectivo contra entrega | 0 % | Dirección (ver limitaciones) |


## 🛠️ Tecnologías

- Java (Swing para la interfaz)
- Apache Ant + NetBeans para compilar
- Componentes `JRadioButton`, `ButtonGroup`, `JLabel`, `JTextField`, `JPanel` y `JFrame`

## 🚀 Cómo compilar y ejecutar

**Requisitos:** JDK 26 (es la versión configurada en `javac.source`, dentro de
`nbproject/project.properties`) y, opcionalmente, Apache Ant.

**Con NetBeans:**
1. Abre la carpeta del proyecto (*File → Open Project*).
2. *Clean and Build* (`Shift + F11`) y luego *Run* (`F6`).

**Con Ant en la terminal** (desde la raíz del proyecto):

```bash
ant clean jar
java -jar dist/CheckoutTiendaOnline.jar
```

## 🗂️ Estructura del proyecto

```
.
├── src/         código fuente y formularios (.form)
├── nbproject/   configuración de NetBeans
├── manifest.mf  manifiesto del .jar
└── build.xml    script de Ant
```

Archivos principales en `src/`:

```
src/
└── newpackage/
    ├── Checkout.java
    └── Checkout.form
```

## 🧩 Cómo está organizado el código

| Clase | Qué hace |
|---|---|
| `Checkout` | La ventana. `actualizarInterfaz()` cambia la comisión y la etiqueta; `hayMetodoSeleccionado()` revisa que haya una opción marcada. |

## ⚠️ Limitaciones conocidas

- Al elegir **Efectivo contra entrega** la pantalla no se actualiza (le falta el evento), así que conserva la comisión y la etiqueta del método anterior.
- El texto escrito en el campo de detalle no se valida ni se guarda.
- La comisión solo se muestra; no se calcula ningún total.


## 👤 Autor

**Alexander Wilson** — [@alexanderwilson001](https://github.com/alexanderwilson001)

## 📄 Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [`LICENSE`](LICENSE).
