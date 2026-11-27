# 📊 Analizador de Embudo de Conversión (Funnel Analytics)

Proyecto desarrollado en **Python puro** para analizar el recorrido de los usuarios dentro de un e-commerce y detectar en qué momento del proceso de compra se pierden más clientes potenciales.

---

## 🧩 ¿De qué trata el proyecto?

En una tienda online, no todos los usuarios que entran terminan comprando. El objetivo de este script es tomar un registro de eventos web y analizar cómo avanzan los usuarios a través de las 4 etapas del embudo:

`visita` ➡️ `registro` ➡️ `carrito` ➡️ `compra`

Para resolverlo, el programa se encarga de:
1. **Limpiar y deduplicar los datos:** Estandarizar los nombres de las etapas y evitar contar dos veces a un mismo usuario si repitió una acción (por ejemplo, recargar la página).
2. **Contar usuarios únicos:** Calcular cuántas personas reales llegaron a cada fase.
3. **Detectar fugas:** Medir qué porcentaje avanza de un paso a otro e identificar dónde ocurre la mayor caída de conversión.

---

## ⚙️ Estructura del código

Siguiendo las directrices del proyecto, no se utilizaron librerías externas (`pandas`, `numpy`, etc.). Todo está resuelto con estructuras nativas de Python (listas, diccionarios, bucles y condicionales) dividido en **3 funciones independientes**:

* `limpiar_agrupar_eventos(eventos)`: Recorre los registros crudos, normaliza el texto con `.lower().strip()` y agrupa los `user_id` sin repetir dentro de cada etapa.
* `contar_usuarios_por_etapa(usuarios_por_etapa)`: Toma los usuarios ya agrupados y devuelve el total numérico por etapa usando `len()`.
* `analizar_fugas(conteo_etapas)`: Compara cada etapa con la siguiente para calcular las tasas de avance y abandono, además de detectar cuál es el paso más crítico.

---

## 📊 Resultados obtenidos

Al ejecutar el análisis sobre el dataset simulado (16 eventos en total correspondientes a 6 usuarios únicos), estos fueron los resultados:

### Conteo por etapa
* **Visita:** 6 usuarios (`U01`, `U02`, `U03`, `U04`, `U05`, `U06`)
* **Registro:** 4 usuarios (`U01`, `U02`, `U03`, `U05`)
* **Carrito:** 3 usuarios (`U01`, `U02`, `U05`)
* **Compra:** 2 usuarios (`U01`, `U05`)

### Conversión entre pasos
| Tramo del embudo | Usuarios que avanzan | Tasa de avance | Tasa de fuga |
| :--- | :---: | :---: | :---: |
| **Visita ➡️ Registro** | 4 de 6 | 66.67% | **33.33%** |
| **Registro ➡️ Carrito** | 3 de 4 | 75.00% | 25.00% |
| **Carrito ➡️ Compra** | 2 de 3 | 66.67% | **33.33%** |

* **Conversión total del embudo (Visita ➡️ Compra):** **33.33%**

---

## 💡 Principales hallazgos

1. **Dos puntos críticos de abandono:** Hay un empate técnico en la mayor caída porcentual (**33.33%**). Por un lado, entre **Visita y Registro** es donde se pierde más volumen de gente (2 usuarios abandonan sin registrarse). Por otro, entre **Carrito y Compra** se pierde 1 de cada 3 usuarios que ya tenían intención clara de compra.
2. **Buen enganche tras el registro:** El paso de **Registro a Carrito** tiene la mejor conversión (**75%**), lo que sugiere que una vez que el usuario crea su cuenta, le resulta fácil encontrar productos y añadirlos.
3. **La limpieza previa es clave:** En los datos originales había una visita duplicada del usuario `U01` y una etapa escrita con mayúscula (`"Visita"` en `U02`). Sin normalizar y deduplicar primero, el cálculo de conversión habría salido mal.

---

## 🚀 Cómo ejecutarlo

1. Descarga el archivo `.py` (o ábrelo directamente en Google Colab).
2. Ejecútalo desde la terminal con Python 3:
   ```bash
   python funnel_analytics.ipynb
