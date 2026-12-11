# Tarea 1 - POO - Jazmin Contreras Bm26520307

## Descripción
Programa en Java que aplica Herencia y Polimorfismo con la clase padre Empleado y sus clases hijas.

## Clases
- Empleado (padre): id, nombre, salario + trabajar()
- Desarrollador (hija): lenguajePrincipal + trabajar() sobrescrito
- Gerente, Diseñador: clases hijas de Empleado

## Diagrama UML - Desarrollador

```mermaid
classDiagram
    class Empleado {
        +int id
        +String nombre
        +double salario
        +trabajar() void
    }
    class Desarrollador {
        +String lenguajePrincipal
        +Desarrollador(int id, String nombre, double salario, String lenguaje)
        +trabajar() void
    }
    Empleado <|-- Desarrollador : hereda de
