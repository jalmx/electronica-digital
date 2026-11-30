---
create_index: true
title: "Práctica 8 - Sistema de alarma"

---

![banner](../assets/banner_class_85.png)

# Práctica 8 - Sistema de alarma [Equipo]

## Objetivo

Diseñar e implementar un sistema digital de seguridad que utilice sensores de presencia, detección de obstáculos y nivel de iluminación para identificar condiciones normales y posibles situaciones de intrusión.
Además, comprenderá la importancia del sensor PIR en los sistemas de seguridad, identificando cómo la detección de movimiento permite activar una respuesta automática ante la presencia de personas en un área protegida.

## Material

| Cantidad | Nombre                  | Descripción   |
|----------|-------------------------|---------------|
| 1        | Multímetro              | Voltímetro    |
| x        | IC 7404                 | Compuerta     |
| x        | IC 7408                 | Compuerta     |
| x        | IC7432                  | Compuerta     |
| x        | Led                     |               |
| 1        | Resistencias 330        |               |
| 2        | Resistencias 1k         |               |
| 1        | Sensor de presencia     | Sensor PIR    |
| 1        | Buzzer                  | Buzzer activo |
| 1        | Dipswitch o push button |               |

## Desarrollo

### Descripción del sistema

Tenemos la siguiente arquitectura, y se debe desarrollar el circuito de control para lograrlo:

![arq](../../assets/arquitectura_alarma.png)

Se requiere diseñar un sistema digital de seguridad para una habitación, almacén o área restringida.

El sistema contará con los siguientes sensores:

- Sensor PIR: detecta movimiento de personas dentro del área protegida.
- Sensor de obstáculo: detecta la presencia de un objeto o una persona en una zona específica de acceso.
- Sensor de luz: detecta si existe iluminación suficiente en el lugar.
El sistema deberá controlar los siguientes actuadores:
- Buzzer: emite una señal sonora cuando se detecta una condición de alarma.
- Lámpara: proporciona iluminación automática cuando se detecta movimiento en condiciones de poca luz o cuando se presenta una intrusión.
- LED OK: indica que el sistema se encuentra en condiciones normales de operación.
Para el diseño lógico, se considerará que todos los sensores entregan señales digitales.

### Definición de las entradas y salidas

#### Entradas:

| Variable | Descripción         | Estado lógico 1    | Estado lógico 0       |
|----------|---------------------|--------------------|-----------------------|
| P        | Sensor PIR          | Detecta movimiento | No detecta movimiento |
| O        | Sensor de obstáculo | Detecta obstáculo  | No detecta obstáculo  |
| L        | Sensor de luz       | Hay luz suficiente | No hay luz suficiente |

#### Salidas:

| Variable | Descripción   | Estado lógico 1 | Estado lógico 0            |
|----------|---------------|-----------------|----------------------------|
| B        | Buzzer        | Activado        | Apagado                    |
| A        | Lámpara       | Encendida       | Apagada                    |
| OK       | LED de estado | Sistema normal  | Alarma o condición anormal |

### Filosofía de operación

El sistema deberá cumplir con las siguientes condiciones:

1. Detección de movimiento en condiciones normales
    - Cuando el sensor PIR detecte movimiento y no exista una condición de intrusión, el sistema deberá encender la lámpara únicamente si el sensor de luz indica que el lugar está oscuro.
    - El buzzer deberá permanecer apagado y el LED OK deberá estar encendido.
2. Detección de movimiento en un área protegida
    - Cuando el sensor PIR detecte movimiento y el sensor de obstáculo indique que existe una condición de intrusión, el sistema deberá activar el buzzer, apagar el LED OK y encender la lámpara.
3. Detección de obstáculo sin movimiento
    - Cuando el sensor de obstáculo detecte una condición anormal, aunque el sensor PIR no detecte movimiento, el sistema deberá activar el buzzer, apagar el LED OK y encender la lámpara.
4. Condición de iluminación suficiente
    - Cuando el sensor de luz indique que existe iluminación suficiente, la lámpara deberá permanecer apagada, independientemente del estado del sensor PIR.
    - Sin embargo, si existe una condición de intrusión detectada por los sensores PIR y de obstáculo, el buzzer deberá activarse y el LED OK deberá apagarse.
5. Sistema en estado normal
    - Cuando no exista movimiento y el sensor de obstáculo no detecte ninguna condición anormal, el LED OK deberá permanecer encendido y el buzzer apagado.
6. Detección de movimiento sin obstáculo
    - Cuando el sensor PIR detecte movimiento, pero el sensor de obstáculo no detecte ninguna condición anormal, el sistema deberá interpretar esta situación como una presencia normal.
    - El buzzer permanecerá apagado y el LED OK encendido. La lámpara se encenderá únicamente si no hay luz suficiente.
7. Detección de obstáculo
    - Siempre que el sensor de obstáculo detecte una condición anormal, el buzzer deberá activarse y el LED OK apagarse, independientemente del estado del sensor PIR.
8. Ausencia de movimiento y obstáculo
    - Cuando el sensor PIR no detecte movimiento y el sensor de obstáculo no detecte ninguna condición anormal, el sistema deberá permanecer en estado normal.
    - El buzzer deberá estar apagado y el LED OK encendido.

<!-- Las condiciones para que se activen los actuadores con base a los sensores son:

1. Si existe presencia, hay un obstáculo y no hay luz, se debe activar el buzzer, el cual indica que hay una presencia en el lugar. Y apagara el led de OK, encender la lámpara.
2. Si no hay luz, ni obstáculo y si hay presencia, se debe encender la lámpara, y estar el led OK encendido, el buzzer apagado
3. Si hay obstáculo, no hay luz y ni presencia, se activa el buzzer, se apaga el led OK, y la lámpara se enciende.
4. Hay luz, la lámpara se debe estar apagada. El resto de sensores no importan.
5. Si no hay presencia, ni obstáculo, el led de OK debe estar encendido
6. Si no hay presencia, ni obstáculo, el buzzer debe estar apagado.
7. Si hay obstáculo, se debe activar el buzzer
8.  Si no hay obstáculo, se debe encender el led de OK -->

## Diseño

Con base a la información anterior, desarrollar el circuito, haciendo uso de la técnica de Algebra o Mapa de Karnaugh. Obtén la tabla de verdad y realiza los pasos necesarios para generar tu circuito de control digital e implementalo.

| PIR | Obstáculo | Luz | Buzzer/LED | Lámpara | LED |
|:---:|:---------:|:---:|------------|---------|-----|
|  0  |     0     |  0  |            |         |     |
|  0  |     0     |  1  |            |         |     |
|  0  |     1     |  0  |            |         |     |
|  0  |     1     |  1  |            |         |     |
|  1  |     0     |  0  |            |         |     |
|  1  |     0     |  1  |            |         |     |
|  1  |     1     |  0  |            |         |     |
|  1  |     1     |  1  |            |         |     |


<!-- | PIR | Obstáculo | Luz | Buzzer/LED | Lámpara | LED |
-----|:---:|:---------:|:---:|------------|---------|-----|----
     |  0  |     0     |  0  | 0          | 1       | 1   |
     |  0  |     0     |  1  | 0          | 0       | 1   |
     |  0  |     1     |  0  | 1          | 1       | 0   |
     |  0  |     1     |  1  | 1          | 0       | 0   |
     |  1  |     0     |  0  | 0          | 1       | 1   |
     |  1  |     0     |  1  | 0          | 0       | 1   |
     |  1  |     1     |  0  | 1          | 1       | 0   |
     |  1  |     1     |  1  | 1          | 0       | 0   | -->

<!-- ### Variables de entrada y salida

| Variable | Descripción                                |
|----------|--------------------------------------------|
| P        | Sensor PIR: 1 = detecta movimiento         |
| O        | Sensor de obstáculo: 1 = detecta obstáculo |
| L        | Sensor de luz: 1 = hay luz suficiente      |
| B        | Buzzer: 1 = activado                       |
| A        | Lámpara: 1 = encendida                     |
| OK       | LED de estado: 1 = sistema normal          |



### Tabla de verdad completa

|   P   |   O   |   L   | B | A | OK |
|:-----:|:-----:|:-----:|:-:|:-:|:--:|
| **0** | **0** | **0** | 0 | 0 | 1  |
| **0** | **0** | **1** | 0 | 0 | 1  |
| **0** | **1** | **0** | 1 | 1 | 0  |
| **0** | **1** | **1** | 1 | 1 | 0  |
| **1** | **0** | **0** | 0 | 1 | 1  |
| **1** | **0** | **1** | 0 | 0 | 1  |
| **1** | **1** | **0** | 1 | 1 | 0  |
| **1** | **1** | **1** | 1 | 1 | 0  |

### Interpretación de algunos casos

- P=0, O=0, L=0: no hay movimiento ni obstáculo, pero está oscuro. El sistema permanece normal y la lámpara apagada.
- P=1, O=0, L=0: se detecta movimiento y está oscuro. La lámpara se enciende, pero no suena la alarma.
- P=1, O=0, L=1: se detecta movimiento, pero hay luz suficiente. La lámpara permanece apagada.
- P=0, O=1, L=1: se detecta un obstáculo. Se activa el buzzer, se enciende la lámpara y se apaga el LED OK, aunque haya luz suficiente. -->
