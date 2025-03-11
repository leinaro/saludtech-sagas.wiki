# Entrega 5

## 1. Atributos de calidad

https://github.com/leinaro/saludtech-sagas/wiki/Atributos-de-calidad

## 2. Link al video

## 3. Link al repositorio

https://github.com/leinaro/saludtech-sagas

## 4. Desarrolló un BFF que sirve como base para el API de CSaaS y todos los servicios fueron desplegados en una plataforma de preferencia.

Cada microservicio ha sido diseñado siguiendo el patrón Backend for Frontend (BFF), lo que permite especializar y agrupar los endpoints de acuerdo con los requisitos específicos de los diferentes clientes que consumen los servicios.

Este enfoque facilita la optimización de las interacciones entre el frontend y los microservicios, reduciendo la sobrecarga en las interfaces de usuario y mejorando la experiencia de los consumidores del sistema. A través del BFF, cada microservicio expone únicamente las funcionalidades relevantes para su contexto, gestionando aspectos como la agregación de datos, transformación de respuestas y optimización de consultas.

![image](https://github.com/user-attachments/assets/5c6dd868-af41-4449-8882-9323d4db7aab)

## 5. Documento con resultados cuantitativos y cualitativos sobre la experimentación realizada (basado en los escenarios de calidad escogidos).

## 6. Refinamiento de diagramas:
### Vista Contexto Modelo C&C
![contexto](https://github.com/user-attachments/assets/e02cf07f-ccc8-4b2a-be51-71bf44eaf3f3)

### Vista Funcional Modelo C&C

Componentes SAGA Orquestador 
![SagaOrquestadorjpg](https://github.com/user-attachments/assets/34d0689d-ae29-4bfe-a6a0-6f2d4454a4a5)

componenetes BFF
![bff](https://github.com/user-attachments/assets/daf2d0d6-a4e3-4247-a4bb-aaf5c0663258)

### Vista Funcional Modelo Módulo
![modulo](https://github.com/user-attachments/assets/1272305e-2c2e-4683-8ab0-9ebdb299613f)



## 7. Deben ser claros los principios de DDD en el diseño: agregaciones, contextos acotados, inversión de dependencias, capas, arquitectura cebolla, etc.
Implementación de Microservicios con Principios de DDD y Arquitectura Hexagonal
En el desarrollo del sistema, se aplicaron principios de Domain-Driven Design (DDD), estableciendo contextos acotados y adoptando arquitectura hexagonal con el objetivo de desacoplar la lógica de negocio de las interfaces externas. Como resultado, se diseñó un repositorio compuesto por cinco microservicios especializados, cada uno con una responsabilidad clara dentro del ecosistema:

* Ingest_data: Responsable de la recepción y validación inicial de los datos antes de su procesamiento.
* Orquestador_saga: Coordina la ejecución de transacciones distribuidas mediante el patrón Saga.
* Processed_data: Encargado del procesamiento y transformación de los datos antes de su almacenamiento.
* Query_data: Optimiza y expone consultas para el entrenamiento de modelos de IA, facilitando su acceso.
* Validacion: Garantiza la integridad y seguridad de los datos antes de que sean consumidos.
Estos microservicios interactúan entre sí a través de comandos y eventos, implementando el patrón Saga con orquestador para gestionar transacciones distribuidas de manera confiable y garantizar la consistencia eventual del sistema.

![image](https://github.com/user-attachments/assets/47c89d54-7299-4787-85d6-380b82756ed0)



