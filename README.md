# Desglose de Impuesto (15%)

Una aplicación web sencilla y eficiente para calcular el desglose de impuestos en facturas que contienen tanto artículos **Exentos** como **Gravados** con un 15% de impuesto.

### 🌐 Demo en vivo
Puedes probar la aplicación directamente aquí: [https://albertoescobar27.github.io/desgloseimpuesto/](https://albertoescobar27.github.io/desgloseimpuesto/)


## 🚀 Funcionalidad

Esta herramienta permite a los usuarios:
- Ingresar el **Total Final** de una factura.
- Especificar el **Monto Exento** (productos o servicios que no pagan impuesto).
- Obtener automáticamente:
    - La **Base Gravada** (el valor neto antes de impuestos).
    - El **Monto del Impuesto (15%)**.
    - Una **Comprobación final** para asegurar que los cálculos cuadren perfectamente.

## 🛠️ Tecnologías utilizadas

- **HTML5**: Estructura semántica.
- **CSS3**: Diseño moderno, responsivo y minimalista con sombras y bordes redondeados.
- **JavaScript (Vanilla)**: Lógica de cálculo inmediata sin dependencias externas.

## 📖 Cómo usarla

1. Abre el archivo `index.html` en cualquier navegador moderno.
2. Ingresa el monto total de la operación en el campo **"Total Final con Impuesto"**.
3. Ingresa la parte que no lleva impuesto en **"Valor Exento"** (si no hay, puedes poner 0).
4. Haz clic en **"Calcular Desglose"**.
5. Los resultados aparecerán instantáneamente en la sección inferior.

## 📐 Fórmula utilizada

La aplicación utiliza la siguiente lógica financiera:
1. `Parte Gravada con Impuesto = Total - Exento`
2. `Base Gravada = Parte Gravada con Impuesto / 1.15`
3. `Impuesto = Base Gravada * 0.15`
