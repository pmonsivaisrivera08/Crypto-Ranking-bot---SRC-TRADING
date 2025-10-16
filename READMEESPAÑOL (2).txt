🚀 Crypto Ranking Bot (Análisis Técnico)
Un potente bot de análisis técnico diseñado para escanear y clasificar las principales criptomonedas (pares USDT) que muestran las señales técnicas más alcistas (bullish) en el mercado. Utiliza una metodología de puntuación avanzada basada en más de 15 indicadores técnicos para ofrecer un ranking claro y conciso de las mejores oportunidades.
El código fuente original (SRC) utiliza CCXT y Pandas para el cálculo de indicadores. Esta versión web simula la presentación de los resultados de ese análisis avanzado.
📋 Tabla de Contenidos
* ✨ Características de la Aplicación
* ⚙️ Tecnologías Utilizadas
* 📊 Metodología de Puntuación (Scoring)
* 🚀 Flujo de Ejecución del Programa
* 🛠️ Cómo Empezar (Ejecución Local)
* 👤 Autor
* 📜 Licencia
✨ Características de la Aplicación
1. Ranking Dinámico: Muestra las Top N criptomonedas clasificadas por un sistema de puntuación avanzado.
2. Scoring Detallado: Permite ver el desglose de los puntos obtenidos por cada activo (ej. MACD Bullish Cross, ADX Strong Uptrend).
3. Diseño Responsivo: Interfaz clara y usable tanto en escritorio como en dispositivos móviles, gracias a Tailwind CSS.
4. Simulación de Datos: Utiliza datos simulados que replican los resultados de tu análisis técnico en Python/Jupyter Notebook.
5. Filtros de Liquidez: El bot original filtra automáticamente los pares con volumen diario insuficiente (configurable) para evitar activos con poca liquidez.
⚙️ Tecnologías Utilizadas
* Frontend (Visualización): React (JSX)
* Estilo: Tailwind CSS
* Lógica de Análisis (SRC Original): Python, CCXT (para conexión a exchanges), Pandas (para manipulación de datos) y Plotly (para gráficos).
📊 Metodología de Puntuación (Scoring)
El ranking se basa en un complejo sistema de pesos que evalúa más de 15 indicadores técnicos. Cada señal alcista confirmada (por ejemplo, MACD cruzando al alza, RSI en zona de sobreventa, SuperTrend en modo COMPRA) añade puntos al score final del activo.
Ejemplo de Criterio Bullish
	Puntuación
	Descripción de la Señal
	MACD Bullish Cross
	15 pts
	La línea MACD cruza la línea de señal hacia arriba.
	ADX Strong Uptrend (> 25)
	15 pts
	El ADX es superior a 25 y la línea +DI es superior a -DI.
	SuperTrend BUY
	10 pts
	El precio se encuentra por encima del indicador SuperTrend.
	CMF > 0 (Acumulación)
	10 pts
	El Flujo de Dinero de Chaikin es positivo, indicando acumulación.
	RSI Oversold (< 30)
	5 pts
	El Índice de Fuerza Relativa está bajo 30 (potencial de rebote).
	🚀 Flujo de Ejecución del Programa
El proceso de clasificación se ejecuta en los siguientes pasos (basado en el código original de Python):
1. Conexión y Descarga: El bot se conecta al exchange (ej. Binance) usando CCXT y descarga la lista de los top MARKET_LIMIT pares USDT con mayor volumen.
2. Filtrado: Se eliminan los pares que no cumplen con el MIN_DAILY_VOLUME_USDT para garantizar liquidez.
3. Obtención de OHLCV: Se descargan los datos históricos (velas) para cada par en el TIMEFRAME especificado.
4. Cálculo de Indicadores: Se aplican las funciones de Pandas y NumPy para calcular todos los indicadores técnicos (RSI, MACD, ADX, etc.).
5. Puntuación: Se itera sobre los últimos valores de los indicadores. Se aplica la lógica de scoring, sumando los puntos de las señales alcistas confirmadas para obtener el SCORE total.
6. Normalización y Ranking: Los scores totales se normalizan a una escala de 0 a 100. El resultado final se ordena y se muestran los TOP_N_RANKING activos.
🛠️ Cómo Empezar (Ejecución Local)
Aunque esta versión de React está diseñada para ser visualizada en Canvas, si deseas ejecutar una versión real con la lógica completa, necesitarás el entorno Python/Jupyter Notebook.
Prerrequisitos de Python
Asegúrate de tener Python 3.8+ instalado.
# Instalar las librerías necesarias
pip install ccxt pandas numpy plotly

Parámetros Configurables
Puedes ajustar las siguientes constantes en la sección de configuración global del notebook de Python para personalizar la búsqueda:
* TIMEFRAME: (e.g., '1d', '4h')
* MARKET_LIMIT: (e.g., 150)
* MIN_DAILY_VOLUME_USDT: (e.g., 150000)
* SCORING_WEIGHTS: Puedes modificar los pesos de cada indicador para priorizar ciertas señales.
👤 Autor
* GitHub: pmonsivaisrivera08