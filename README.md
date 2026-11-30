# SIMULADOR INTERACTIVO DE CONTROL DE RIEGO AGRÍCOLA

**Desarrollado por:** VISUALITI SAS  
**Proyecto:** Desarrollo de juego de control de riego inteligente  
**Tecnología:** HTML5, CSS3 y JavaScript  
**Versión:** 1.0

## 1. Descripción general
Aplicación web interactiva diseñada para simular y representar visualmente la dinámica de humedad del suelo en un cultivo de limón (*Citrus limon*), mediante un entorno de gamificación que permite evaluar las decisiones de suministro de agua.

El simulador representa tres condiciones hídricas: déficit, humedad ideal y exceso. El usuario debe controlar el riego para mantener la humedad dentro de los límites establecidos durante un ciclo simulado de 60 días.

El sistema incorpora variaciones temporales de humedad, eventos de precipitación, penalizaciones por permanencia en condiciones hídricas inadecuadas, representación gráfica en tiempo real y evaluación final del manejo del agua.

## 2. Arquitectura del software
El proyecto está desarrollado en un único archivo HTML, que integra tres componentes principales:

| Tecnología | Función |
|---|---|
| HTML5 | Estructura de la interfaz y elementos del juego. |
| CSS3 | Diseño visual, distribución, colores y adaptación de pantalla. |
| JavaScript | Lógica de simulación, cálculos, eventos y controles. |
| Canvas API | Representación gráfica del cultivo, humedad, franjas y eventos ambientales. |

No requiere instalación de dependencias externas ni conexión a una base de datos. Se ejecuta directamente desde un navegador web compatible con HTML5 y JavaScript.

## 3. Modelo de humedad del suelo

La variable principal del simulador es la humedad del suelo, representada mediante un valor porcentual entre 0 % y 100 %.

El sistema utiliza los siguientes rangos de operación:

| Condición hídrica | Rango |
|---|---:|
| Déficit hídrico | Menor de 30 % |
| Humedad ideal | 30 % – 50 % |
| Exceso hídrico | Mayor de 50 % |

Estos límites se encuentran definidos mediante las variables:

```javascript
const idealLow = 30;
const idealHigh = 50;
```

La humedad inicial de cada partida es del 40 %.

### 3.1. Dinámica de humedad
La variación de humedad depende de la intervención del usuario y de las condiciones ambientales simuladas.

La dinámica normal está representada mediante:

```javascript
moisture += watering ? 19 * dt : -5.2 * dt;
```

Donde:

- `moisture`: humedad actual del suelo.
- `watering`: estado del control de riego.
- `dt`: intervalo de tiempo transcurrido entre actualizaciones.
- `19`: tasa de incremento de humedad durante el riego.
- `-5.2`: tasa de disminución de humedad cuando no se está regando.

Los valores representan tasas de variación en puntos porcentuales por segundo simulado, según el tiempo de ejecución del programa.

La humedad se limita al intervalo de 0 % a 100 %.

### 3.2. Variación ambiental
El simulador incorpora una variación adicional cada 0,5 segundos:

- Primera mitad del segundo: disminución de 3 puntos porcentuales, representando evaporación.
- Segunda mitad del segundo: incremento de 3 puntos porcentuales, representando recuperación de humedad.

Este comportamiento se mantiene durante toda la partida y es independiente del control de riego.

### 3.3. Evento de precipitación

Durante cada partida se genera un único evento de lluvia en un instante aleatorio entre los segundos 8 y 20.

Características:
- Incremento instantáneo de 10 puntos porcentuales de humedad.
- Límite máximo de humedad: 100 %.
- Representación visual mediante gotas de lluvia animadas.
- El evento no se repite durante la misma partida.

## 4. Escala temporal de simulación
El juego utiliza una escala temporal acelerada:

**1 segundo de juego = 1 día simulado.**

La duración máxima de una partida es de 60 segundos, equivalentes a 60 días de simulación.

El tiempo se controla mediante `requestAnimationFrame()` y el cálculo del intervalo transcurrido entre actualizaciones mediante `performance.now()`.

La variable `elapsed` almacena el tiempo acumulado de la partida.

## 5. Sistema de control de riego

El usuario puede controlar el suministro de agua mediante:

- Barra espaciadora.
- Flecha hacia arriba.
- Clic o pulsación sobre el escenario.
- Pulsador físico compatible con entrada de teclado, mediante un encoder USB o un dispositivo configurado para emular teclas.

El estado de riego se gestiona mediante la variable booleana `watering`.

Cuando el control permanece activado, la humedad aumenta según la tasa definida en el modelo.

## 6. Sistema de penalización y vidas
El jugador comienza con tres vidas.

El sistema identifica dos condiciones de riesgo:
- Exceso hídrico: humedad superior al 50 %.
- Déficit hídrico: humedad inferior al 30 %.

La lógica de penalización funciona de la siguiente manera:

1. Al ingresar en una zona de riesgo se descuenta una vida.
2. Por cada seis segundos adicionales de permanencia en esa misma zona se descuenta otra vida.
3. Al regresar a la zona ideal se reinicia el contador de permanencia.
4. Si se cambia directamente de una zona de riesgo a la otra,
