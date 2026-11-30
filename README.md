# Contador y Temporizador Deportivo Modular

Proyecto presentado y defendido en la **XII Expo Feria de Haceres** del **Instituto Universitario San Francisco (IUSF)** (noviembre de 2026), diseñado para el control de tiempo y puntuación en eventos deportivos universitarios mediante una arquitectura modular.

## Arquitectura del Sistema

* **Módulo de temporizador:** Implementado con **Arduino Uno** y visualización mediante pantalla **I2C** para el control y presentación del cronómetro de juego.
* **Módulo de marcador/contador:** Implementado con **Arduino Mega** para gestionar el puntaje; cada segmento de los displays de 7 segmentos recibe alimentación directa de **12 V** y conmuta su retorno negativo hacia circuitos integrados **ULN2003 / ULN2003A** (arreglos Darlington), aislando y soportando la carga del microcontrolador.

## Equipo de Desarrollo (IUSF)

* **Naudy Guerrero**
* **Renato Nava**
* **Miguel Inciarte**
* **Ángel**

## Evidencias y Recursos

* Participación y defensa en la **XII Expo Feria de Haceres — IUSF** (noviembre de 2026).
