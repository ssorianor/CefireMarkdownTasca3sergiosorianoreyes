---
marp: true
theme: prog-modular
paginate: true
---
<!-- _class: portada -->
<!-- _paginate: false -->

# Programación Modular  
Curso 2025 - 2026  

---

## Índice

1. [Introducción](#1-introducción)  
2. [Características](#2-características)  
3. [Estructura modular](#3-estructura-modular)  
4. [Funciones](#4-funciones)  
5. [Resumen de conceptos clave](#5-resumen-de-conceptos-clave)

---

## 1. Introducción

La programación modular es un modelo de programación que consiste en dividir un programa en módulos o subprogramas con el fin de hacerlo más legible y manejable.

![Imatge1](./DescompModular.jpg)

Es una evolución de la programación estructurada para problemas más grandes y complejos.

---

### División de problemas

Un problema complejo es dividido en varios subproblemas más simples.

Los subproblemas pueden dividirse en otros hasta obtener subproblemas lo suficientemente sencillos.

**Técnica: Divide y vencerás**

Ejemplo: Programa para convertir temperaturas

![Imatge2 w:500px](./ProgModEjemploConversorTemperaturas.png)

---

### Ventajas

- Reduce la complejidad de un programa  
- Reutilización del código  
- Mejora la claridad y legibilidad del código  
- Mejora el diseño y la depuración  
- Facilita el mantenimiento  
- Permite la multiprogramación  

---

## 2. Características

### Independencia funcional

- :white_check_mark: Un módulo debe realizar una única tarea  
- :white_check_mark: Comunicarse lo menos posible con otros módulos  
- :white_check_mark: Dividir hasta lograr independencia adecuada  

### Criterios

- **Acoplamiento**: dependencia entre módulos  
- **Cohesión**: relación interna del módulo  

---

### Acoplamiento

#### Acoplamiento normal

- Datos: intercambio de datos simples  
- Estampado: estructuras compuestas  
- Control: flags para lógica  

#### Otros tipos

- Global: comparten memoria  
- Por contenido: acceso directo a datos internos  

**Recomendado: Acoplamiento por datos**

---

### Cohesión

Tipos de cohesión:

- Funcional  
- Secuencial  
- Comunicacional  
- Procedural  
- Temporal  
- Lógica  
- Casual  

**Recomendado: Funcional, secuencial o comunicacional**

---

## 3. Estructura modular

Un módulo se compone de:

- **Interfaz**: entrada y salida de datos  
- **Implementación**: operaciones internas  

Desde fuera es una **caja negra**, concepto de **abstracción**.

---

## 4. Funciones

- Existe un módulo principal (**main**)  
- Gestiona subalgoritmos  
- Los subalgoritmos son llamados desde un módulo padre  
- Los módulos hijos devuelven resultados  

![Imatge3](./subalgoritmo.png)

---

### Subprogramas

Los subprogramas se llaman funciones y procedimientos.

Un subprograma:

1. Acepta datos de entrada  
2. Procesa los datos  
3. Devuelve resultados  

El algoritmo principal construye la solución global.

---

### Diferencias

- **Funciones**: devuelven un resultado  
- **Procedimientos**: no devuelven valor  

En Java:

- Los procedimientos devuelven `void`  

Los datos se reciben mediante argumentos.

---

### Ejemplo

Algoritmo que pide el radio de una circunferencia y devuelve:

- Área  
- Longitud  

![Imatge4](./ejemplo_radio.png)

---

### Ejemplo sin funciones

```java
final double PI = 3.141592;
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    double radio = sc.nextDouble(); 
    double area = PI * radio * radio;
    double longitud = 2 * PI * radio;
    System.out.println("El área es: "+area);
    System.out.println("La longitud es: "+longitud);
}
```
---
### Ejemplo con funciones

```java
final double PI = 3.141592;

public static double Area (double radio) { 
    return PI * radio * radio;
}

public static double Circunferencia (double radio) {
    return 2 * PI * radio;
}

public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    double radio = sc.nextDouble(); 
    double area = Area(radio);
    double longitud = Circunferencia(radio);
    System.out.println("El área es: "+area);
    System.out.println("La longitud es: "+longitud);
}
```

---

## 5. Resumen de conceptos clave

| Concepto        | Descripción                                                                 | Recomendación                          |
|----------------|-----------------------------------------------------------------------------|----------------------------------------|
| Modularidad    | División de un programa en módulos independientes                          | Dividir problemas grandes              |
| Acoplamiento   | Nivel de dependencia entre módulos                                         | Bajo (mejor por datos)                 |
| Cohesión       | Grado de relación entre elementos de un módulo                             | Alta (funcional o secuencial)          |
| Interfaz       | Parte del módulo que define entradas y salidas                             | Clara y bien definida                  |
| Implementación | Lógica interna del módulo                                                  | Oculta (abstracción)                   |
| Función        | Subprograma que devuelve un valor                                          | Usar para cálculos                     |
| Procedimiento  | Subprograma que no devuelve valor (`void` en Java)                         | Usar para acciones                     |
| Abstracción    | Ocultar detalles internos mostrando solo lo necesario                      | Pensar en módulos como "caja negra"    |