# 🧩 Reto de Modelado y Transformación de Datos en Power BI

## 📘 Descripción del proyecto
Este ejercicio forma parte del módulo de **Obtención y Transformación de Datos** del Máster en *Data Analytics* de ThePower Business School.  
El objetivo principal ha sido **construir un modelo de datos eficiente** en Power BI a partir del dataset proporcionado, aplicando criterios de limpieza, normalización y diseño de modelo estrella.

---

## 🗂️ Fuente de datos
Los archivos originales se han descargado desde el siguiente enlace:  
[Dataset RetoModeladoDatos](https://s3.amazonaws.com/staticcontent.thepowermba/Bootcamp+Data+%26+Analytics/PowerBI/RetoModeladoDatos/RetoObtencionTransformacion.zip)

---

## 🧱 Estructura del modelo de datos

Se han generado cuatro tablas principales:

| Tipo | Nombre de tabla | Descripción |
|------|------------------|-------------|
| **Hechos** | `Ventas` | Contiene los registros de transacciones. Incluye las claves de relación hacia las tablas de dimensiones (Producto, Vendedor y Objetivo). |
| **Dimensión** | `Vendedores` | Detalla la información de los vendedores. Se han creado columnas derivadas para segmentación y análisis. |
| **Dimensión** | `Productos` | Contiene la información de los productos vendidos. Se han mantenido solo los campos relevantes. |
| **Dimensión** | `Objetivos` | Define los objetivos de venta por mes y año. Se ha generado un campo de fecha a partir de las columnas de texto de mes y año. |

---

## 🧹 Limpieza y transformación de datos

### Tabla `Ventas`
- Se eliminaron columnas redundantes y no necesarias para el análisis.
- Se conservaron únicamente las claves que permiten relacionar con las tablas de dimensiones:
  - `ID_Vendedor`
  - `ID_Producto`
  - `ID_Objetivo`
- Se revisaron tipos de datos y formatos para garantizar integridad relacional.

### Tabla `Vendedores`
- Se eliminaron columnas no relevantes para el modelo.
- Se renombraron encabezados para mejorar la legibilidad.
- **Nueva columna calculada:**
  ```powerquery
  if [Año_incorporación] <= 2019 then "Vendedor Antiguo" else "Nueva Incorporación"

  → Esta transformación clasifica a los vendedores según su año de ingreso.

Sustitución de valores:

"Gerencia Comercial 1", "Gerencia Comercial 2", "Gerencia Comercial 3"
→ reemplazados por
"Región 1", "Región 2", "Región 3"

Tabla Productos

Normalización de campos y eliminación de columnas no utilizadas.

Ajuste de formatos numéricos y de texto.

Tabla Objetivos

Creación de una columna personalizada de fecha combinando mes y año:

#date([Año], Date.Month(Date.FromText([Mes Nombre] & " 1")), 1)


→ Permite análisis temporal y conexión con modelos de calendario.

🧠 Diseño del modelo

Se ha implementado un modelo en estrella (Star Schema):

         ┌──────────────┐
         │  Vendedores  │
         └──────┬───────┘
                │
         ┌──────▼───────┐
         │   Ventas     │
         └──────┬───────┘
                │
     ┌──────────▼──────────┐
     │     Productos       │
     └──────────┬──────────┘
                │
          ┌─────▼─────┐
          │ Objetivos │
          └───────────┘


Relaciones:

Ventas[ID_Vendedor] → Vendedores[ID_Vendedor]

Ventas[ID_Producto] → Productos[ID_Producto]

Ventas[ID_Objetivo] → Objetivos[ID_Objetivo]

📊 Resultados y buenas prácticas aplicadas

Modelo optimizado con mínima redundancia y relaciones claras.

Consistencia en formatos de fecha, texto y numéricos.

Creación de campos calculados y transformaciones lógicas.

Nomenclatura descriptiva en campos y tablas.

Estructura preparada para análisis de desempeño, antigüedad de vendedores y cumplimiento de objetivos.

💾 Entrega final

Archivo entregado: Reto_ModeladoDatos_AntonioRomero.pbix

Repositorio: github.com/AntonioRomero/Reto_Power_Query

🧠 Autor

Antonio Romero
Continuous Improvement & VoC Team Leader | Data Analyst | Power BI & SQL Developer
