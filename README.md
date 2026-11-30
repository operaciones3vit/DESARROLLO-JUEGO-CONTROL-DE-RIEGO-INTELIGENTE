# VISUALITI SAS – Simulador Interactivo de Control de Riego Inteligente

Desarrollador: VISUALITI SAS  
Proyecto: Simulador de gestión de humedad del suelo en cultivos agrícolas  
Versión: 1.0  
Tecnología: HTML5, CSS3 y JavaScript  
Tipo de aplicación: Aplicación web interactiva basada en Canvas 2D.

---

## 1. Descripción general
- El proyecto consiste en un simulador interactivo orientado a la representación didáctica de la dinámica de humedad del suelo en un cultivo.
- El sistema permite visualizar y controlar las variaciones de humedad mediante una interfaz gráfica que representa tres condiciones hídricas: déficit, humedad ideal y exceso.
- El usuario interviene directamente sobre el suministro de agua y debe mantener la humedad dentro de los límites establecidos durante un ciclo de simulación de 60 días.
- El programa incorpora una representación gráfica del comportamiento hídrico, eventos de precipitación, variaciones ambientales, penalizaciones por permanencia en
  condiciones críticas y evaluación final del manejo del riego.

## 2. Arquitectura tecnológica
El programa está desarrollado utilizando tecnologías web nativas, sin requerir frameworks ni dependencias externas.
| Tecnología | Función |
|---|---|
| HTML5 | Estructura de la interfaz y elementos del juego. |
| CSS3 | Diseño visual, distribución y estilos de los componentes. |
| JavaScript | Lógica de simulación, control de variables y eventos. |
| Canvas 2D | Representación gráfica del árbol, suelo, humedad, lluvia y curva de comportamiento. |
| GitHub Pages | Publicación y acceso web al simulador. |

La aplicación se ejecuta directamente desde un navegador compatible con HTML5 y JavaScript.

## 3. Parámetros principales de simulación
La variable principal del sistema es la humedad del suelo, expresada en porcentaje (%).
Los límites de clasificación configurados son:
| Condición | Intervalo |
|---|---:|
| Déficit hídrico | Menor de 30 % |
| Humedad ideal | 30 % – 50 % |
| Exceso hídrico | Mayor de 50 % |

El valor inicial de humedad es del 40 %.
Estos límites son parámetros configurables del simulador y no representan umbrales agronómicos universales.

## 4. Modelo de dinámica de humedad
La humedad se actualiza continuamente mediante un proceso de integración temporal basado en el intervalo de actualización del juego.
La dinámica normal implementada considera dos condiciones:
- Riego activo: incremento de 19 puntos porcentuales por segundo.
- Riego inactivo: disminución de 5,2 puntos porcentuales por segundo.
La variación se limita al intervalo de 0 % a 100 %.

### 4.1. Variación ambiental
Se incorpora una perturbación ambiental periódica que modifica la humedad cada medio segundo:
- Primera mitad del ciclo (0,5 segundos): disminución de 3 puntos porcentuales, simulando evaporación.
- Segunda mitad del ciclo (0,5 segundos): incremento de 3 puntos porcentuales, simulando recuperación de humedad.
Este comportamiento se repite durante toda la partida y actúa adicionalmente a la dinámica normal de riego.

### 4.2. Evento de precipitación
El simulador genera un evento aleatorio de lluvia durante cada partida.
Características:
- Momento de ocurrencia: entre los segundos 8 y 20.
- Incremento de humedad: 10 puntos porcentuales.
