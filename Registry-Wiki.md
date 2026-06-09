# Inicio

## Dominio

Sistema de **Registraduría** para registrar votantes. Valida que la persona cumpla requisitos legales (mayor de edad, viva, ID válido) antes de persistirla.

## Propósito

Exponer un endpoint REST `POST /register` que reciba datos de un ciudadano y retorne el resultado del registro como texto plano (`VALID`, `DUPLICATED`, `UNDERAGE`, `DEAD`, `INVALID`).

## Miembros del equipo

Ver [`integrantes.txt`](https://github.com/llipiterdev/registry/blob/main/integrantes.txt) en el repositorio.

## Stack

- **Framework:** NestJS (adaptación del taller Java/Spring Boot)
- **BD en memoria:** better-sqlite3 (equivalente a H2)
- **Pruebas:** Jest + supertest (equivalente a JUnit + Mockito + TestRestTemplate)

## Enlaces al código

- Caso de uso: [`src/application/usecase/registry.usecase.ts`](../src/application/usecase/registry.usecase.ts)
- Controlador: [`src/delivery/rest/registry.controller.ts`](../src/delivery/rest/registry.controller.ts)
- Repositorio: [`src/infrastructure/persistence/registry.repository.ts`](../src/infrastructure/persistence/registry.repository.ts)