# Bitácora de supervivencia — TrámiteFácil+

**Estudiante:** Ana Sofía Campos Garita
**Sección:** 11-6
**Fecha:** 28/8/2026

## Escenario

Durante la ejecución de la prueba de performance (JMeter, listado de trámites
con 800 registros simulados — ver Anexo 1), el servidor principal de
TrámiteFácil+ se satura y queda fuera de línea.

## 1. Identificación

<!-- ¿Cómo se detectó que el servidor había caído? ¿Qué señal o dato lo evidenció? -->
Ya no era posible ingresar correctamente al servidor, los usuarios no estaban logrando agendar correctamente sus trámites



## 2. Contención

<!-- ¿Qué acción se tomó de inmediato para limitar el impacto? -->
En caso de tener activar inmediatamente la redundancia del servidor para que los usuarios no se queden sin servicio y puedan seguir accediendo a al sistema de trámites, luego de eso hacer una revisión de los logs del servidor a ver que evento fue el que su causo caída



## 3. Recuperación

<!-- ¿Qué acción concreta permitió que el sistema siguiera operando para
     trámites urgentes? Esta acción debe reflejarse en un commit de este
     repositorio con un mensaje descriptivo. -->
Se hará la activación de un servidor secundario 
que provea los mismos servicios que el servidor principal.


**Commit de recuperación:** (pegue aquí el hash o el mensaje del commit)

## 4. Aprendizaje / mejora

<!-- ¿Qué estrategia complementaria (respaldo, redundancia o monitoreo)
     hubiera anticipado este resultado, en relación con el criterio de
     performance del Anexo 1 (listado de trámites en menos de 4 segundos)? -->

