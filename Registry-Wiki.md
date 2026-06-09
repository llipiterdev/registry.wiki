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

- Caso de uso: [`registry.usecase.ts`](https://github.com/llipiterdev/registry/blob/main/src/application/usecase/registry.usecase.ts)
- Controlador: [`registry.controller.ts`](https://github.com/llipiterdev/registry/blob/main/src/delivery/rest/registry.controller.ts)
- Repositorio: [`registry.repository.ts`](https://github.com/llipiterdev/registry/blob/main/src/infrastructure/persistence/registry.repository.ts)
