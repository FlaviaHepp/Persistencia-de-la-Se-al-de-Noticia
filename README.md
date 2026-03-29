# 📰Persistencia de la Señal de Noticia

Análisis de la Evolución del Gap Post-Evento

## 📌Descripción

Este proyecto mide la persistencia de la reacción del mercado tras un evento corporativo, evaluando si el gap inicial de precio:
- se mantiene,
- se revierte,
- o se amplifica en los días posteriores.

En lugar de analizar solo el impacto inmediato de una noticia, el foco está en determinar si el mercado “acertó” en la primera reacción o si ajustó su valoración con el paso del tiempo.

## 🧠Insight clave

- Cuando una empresa (ej. NVDA) reporta ganancias positivas y genera un gap alcista, ¿el precio 5 días después confirma ese movimiento o lo revierte?

La persistencia del movimiento sugiere:
- Validación fundamental del evento
- Compras de seguimiento institucional
- Menor probabilidad de “gap falso”

## 📊Valor de negocio

Este análisis es clave para:

- Trading basado en noticias
Decidir si operar el gap o esperar confirmación.

- Gestión de riesgo
Distinguir gaps que tienden a revertirse de los que se consolidan.

- Backtesting de estrategias event-driven
Medir la calidad histórica de las reacciones iniciales.

- Análisis de eficiencia de mercado
Evaluar si el precio incorpora correctamente la información desde el inicio.

## 🗂️Estructura de datos requerida

- eventos_corporativos
- ticker_id
- fecha
- tipo_evento (filtrado a 'Ganancias')
- precios_diarios
- ticker_id
- fecha
- open
- close

## ⚙️Lógica del análisis

- Precio pre-evento
- Se obtiene el cierre del día anterior al evento.
- Reacción inicial

Se calcula el gap de apertura:

(Apertura_evento − Cierre_pre_evento) / Cierre_pre_evento


*Confirmación posterior*

Se mide el precio de cierre 5 días después del evento.

*Rendimiento total*

(Cierre_5_días − Cierre_pre_evento) / Cierre_pre_evento


*Clasificación*

Si el rendimiento total supera al gap inicial → Persistencia

Caso contrario → Reversión parcial

## 📈Interpretación de resultados

- Persistencia
- El mercado continuó comprando tras la noticia
- Alta convicción institucional
- Señal de calidad fundamental
- Reversión parcial
- Reacción inicial exagerada
- Toma de ganancias temprana
- Posible sobre-reacción emocional

## 🚀Posibles extensiones

- Medir persistencia a 3, 10 o 20 días
- Separar gaps positivos vs. negativos
- Comparar por sector o país
- Incorporar volumen post-evento
- Construir un Índice de Calidad de la Reacción a Noticias

## 🧪Notas técnicas

- Se asumen 5 días naturales; puede adaptarse a días hábiles.

Recomendado indexar:

eventos_corporativos (ticker_id, fecha, tipo_evento)

precios_diarios (ticker_id, fecha)

Ideal combinar con filtros de liquidez para evitar gaps espurios.

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.

***
📊 **¿Las noticias generan movimiento… o tendencia?**

Cuando una empresa publica resultados, muchas veces vemos un **gap de apertura**.
Pero la verdadera pregunta no es qué pasa ese día… sino **qué pasa después**.

👉 Analicé la **persistencia de la señal tras eventos de Ganancias**, comparando el gap inicial con el rendimiento acumulado a 5 días.

💡 **Insight clave:**
En casos como NVIDIA, un gap positivo tras resultados no solo puede sostenerse…
sino incluso **amplificarse en los días siguientes**.

---

📈 **¿Qué medí?**

* Gap inicial: *(Open evento vs. Close previo)*
* Rendimiento total a 5 días
* Comparación entre ambos para detectar:

  * ✅ **Persistencia** → el movimiento continúa
  * ⚠️ **Reversión parcial** → el mercado corrige el impulso inicial

---

🧠 **¿Cómo interpretarlo?**

* Persistencia → señal fuerte, posible *post-earnings drift*
* Reversión → sobre-reacción inicial del mercado
* Diferencia entre ambos → clave para estrategias *event-driven*

---

⚡ **¿Por qué importa?**

Porque muchas oportunidades no están en el primer movimiento…
sino en lo que el mercado hace después de digerir la información.

---

📌 Pregunta para la comunidad:
¿Operan el gap inicial… o prefieren posicionarse para capturar la continuación?

#QuantFinance #Trading #DataScience #StockMarket #Earnings #Alpha #SQL #Analytics
