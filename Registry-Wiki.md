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

# Tipos de pruebas

| Tipo | Qué valida | Herramienta | Ubicación en el proyecto |
|------|-----------|-------------|--------------------------|
| **Unitaria / Mock** | Lógica de `Registry` aislada, sin BD real | Jest mocks | `src/application/usecase/registry-with-mock.spec.ts` |
| **Integración** | `Registry` + `RegistryRepository` con BD real en memoria | Jest + SQLite | `src/application/usecase/registry.spec.ts` |
| **Sistema (HTTP)** | Endpoint completo `POST /register` como caja negra | supertest | `test/delivery/rest/registry.controller.e2e-spec.ts` |

## Diferencias clave

- **Unitarias/Mocks:** no levantan infraestructura; simulan el puerto con `jest.fn()`.
- **Integración:** verifican persistencia real (`existsById`, `findById`).
- **Sistema:** no conocen clases internas; solo envían HTTP y validan status + body.

## Equivalencias con el taller Java

| Java | NestJS |
|------|--------|
| JUnit | Jest |
| Mockito `when/verify/never` | Jest `mockReturnValue/toHaveBeenCalled/not.toHaveBeenCalled` |
| H2 | better-sqlite3 `:memory:` |
| TestRestTemplate | supertest |
| JaCoCo | Jest coverage (`coverage/lcov-report/index.html`) |

