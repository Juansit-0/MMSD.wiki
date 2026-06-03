# Sistema Backend "Montaña Margarita"

![Documentación](https://img.shields.io/badge/Documentación-Wiki-0075ca?style=for-the-badge&logo=readthedocs&logoColor=white) ![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

Backend de gestión operativa para el restaurante familiar **Montaña Margarita**, ubicado en zona rural. Sustituye el manejo manual con libreta de papel y calculadora por una API REST que gestiona pedidos por mesa, facturación automática, reportes y autenticación por rol mediante PIN + JWT.

---

## Índice de la wiki

| Página | Contenido |
|--------|-----------|
| [00. Introducción](00.-Introducci%C3%B3n) | Propósito, convenciones, alcance, audiencia y referencias. |
| [01. Descripción general](01.-Descripci%C3%B3n-General) | Vistas 4+1: contexto, componentes, clases, desarrollo y despliegue. |
| [02. Características del sistema](02.-Caracter%C3%ADsticas-del-Sistema) | Historias de usuario (`USxxx`) por módulo y matriz de trazabilidad. |
| [03. Requisitos no funcionales](03.-Requisitos-no-Funcionales) | Objetivos (`OBJ`), restricciones (`RT`), RNF y escenarios de calidad (`EC`). |

---

## Módulos

El sistema se reparte en **tres módulos funcionales** que corresponden 1:1 con los componentes del diagrama de arquitectura:

| Módulo | Responsabilidad |
|--------|-----------------|
| **Autenticación** | Login por usuario + PIN, emisión de JWT, control de acceso por rol (`MESERO`, `ADMINISTRADOR`) y gestión de usuarios. |
| **Pedidos** | Catálogo (categorías, productos), mesas, ciclo de vida del pedido (estados `ABIERTO`, `EN_CURSO`, `CERRADO`, `FACTURADO`, `CANCELADO`) y modificación de items. |
| **Facturación** | Emisión de factura a partir de pedido cerrado, registro de método de pago, snapshot inmutable de items y reportes de ventas. |

---

## Stack tecnológico

* **Java 17** (LTS) — lenguaje único del proyecto.
* **Spring Boot 3.2.5** — framework con Tomcat embebido.
* **Spring Data MongoDB** — acceso a datos.
* **Spring Security + jjwt** — autenticación stateless con JWT.
* **MongoDB 7** — base de datos no relacional.
* **Swagger UI (springdoc-openapi 2.5)** — documentación interactiva.
* **Maven 3.9** — build.

---

## Problema que resuelve

El restaurante opera de forma totalmente manual: el mesero anota el pedido en libreta, lo cuelga en un alambre en caja, el administrador busca la nota, suma con calculadora y cobra. Esto produce:

* Pérdida frecuente de notas físicas.
* Errores aritméticos en horas pico.
* Cobros erróneos por letra ilegible.
* Demoras visibles para el cliente.
* Cero trazabilidad financiera, sin reportes ni historial auditables.
* Riesgo de pérdidas y fraude no detectable.

El sistema introduce captura digital del pedido, cálculo automático del total, facturación inmediata desde un pedido cerrado, control de acceso por rol y reportes consultables, manteniendo simplicidad operativa (PIN corto, despliegue Docker reproducible, tolerancia a cortes de energía).
