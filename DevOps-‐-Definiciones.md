# Guía de Ramas: Git Flow

## Introducción
Git Flow es una metodología de control de versiones que proporciona un marco estructurado para el desarrollo de software, utilizando ramas de Git para diferentes etapas del ciclo de vida del proyecto. Esta guía detalla las ramas utilizadas en Git Flow y las convenciones de nomenclatura recomendadas.

## Ramas principales
* main (o master): Representa la versión estable y liberada del producto. Solo se deben fusionar aquí los cambios provenientes de la rama release.
* develop: Es la rama principal de desarrollo, donde se integran todas las nuevas funcionalidades.

## Ramas de soporte
* feature: Se crean a partir de develop para desarrollar nuevas funcionalidades. Una vez completadas, se fusionan de vuelta a develop.
* release: Se crean a partir de develop para preparar una nueva versión. Una vez que se completa la versión, se fusiona en main y develop, y se crea una etiqueta (tag) para marcar la versión.
* hotfix: Se crean a partir de main para corregir errores críticos en la versión ya liberada. Una vez corregidos, se fusionan en main y develop.
Convenciones de nomenclatura
feature/nombre_de_la_funcionalidad: Por ejemplo, feature/nueva-interfaz
release/version: Por ejemplo, release/1.0.0
hotfix/numero_de_ticket: Por ejemplo, hotfix/123

## Flujo de trabajo típico

* Crear una nueva rama feature: Para comenzar a trabajar en una nueva funcionalidad, se crea una rama feature a partir de develop.
Desarrollar la funcionalidad: Se realizan los cambios necesarios en la rama feature.
Fusionar en develop: Una vez que la funcionalidad está completa, se fusiona la rama feature en develop.
* Crear una rama release: Cuando se tiene un conjunto de funcionalidades listas para ser liberadas, se crea una rama release a partir de develop.
* Preparar la versión: Se realizan las últimas pruebas y ajustes en la rama release.
* Liberar: Se fusiona la rama release en main y develop, y se crea una etiqueta para marcar la versión.
* Corregir errores: Si se detecta un error crítico en una versión liberada, se crea una rama hotfix a partir de main, se corrige el error y se fusiona en main y develop.

## Diagrama de flujo (opcional)

Ejemplo de diagrama Mermaid
```sh
flowchart LR
    A(develop) --> B{Crear rama feature}
    B --> C(Desarrollar)
    C --> D{Fusionar en develop}
    D --> E{Crear rama release}
    E --> F(Preparar versión)
    F --> G{Liberar}
    G --> H(main)
    G --> A
    H --> I{Hotfix}
    I --> H
    I --> A
```