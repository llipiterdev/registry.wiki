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


# Arquitectura limpia

```mermaid
flowchart TB
    subgraph delivery ["delivery (REST)"]
        Controller["RegistryController"]
        Filter["RegistryExceptionFilter"]
    end

    subgraph application ["application"]
        UseCase["Registry (use case)"]
        Port["RegistryRepositoryPort"]
    end

    subgraph domain ["domain"]
        Person["Person"]
        Enums["Gender / RegisterResult"]
        Constants["MIN_VOTER_AGE"]
    end

    subgraph infrastructure ["infrastructure"]
        Repo["RegistryRepository"]
        Record["RegistryRecord"]
        DB[("SQLite :memory:")]
    end

    Controller --> UseCase
    Controller --> Filter
    UseCase --> Port
    UseCase --> Person
    Port -.-> Repo
    Repo --> DB
    Repo --> Record
```

## Capas

| Capa | Responsabilidad | Archivos principales |
|------|----------------|---------------------|
| `domain` | Reglas y modelos del negocio | `Person`, `Gender`, `RegisterResult`, constantes |
| `application` | Casos de uso y puertos | `Registry`, `RegistryRepositoryPort` |
| `infrastructure` | Persistencia | `RegistryRepository`, `RegistryRecord` |
| `delivery` | Exposición HTTP | `RegistryController`, filtros de excepción |

## Flujo de registro

1. Cliente envía `POST /register` con JSON.
2. `RegistryController` convierte DTO → `Person`.
3. `Registry.registerVoter()` aplica reglas de negocio.
4. Si es válido, `RegistryRepository.save()` persiste en SQLite.
5. Retorna texto plano con el resultado.


# Pruebas de integración

## Conexión entre capas

Las pruebas de integración instancian el repositorio real (`RegistryRepository`) con SQLite en memoria y lo inyectan directamente en el caso de uso (`Registry`), sin framework de DI:

```typescript
repo = new RegistryRepository(':memory:');
repo.initSchema();
repo.deleteAll();
registry = new Registry(repo);
```

## Base de datos

Equivalente a H2 del taller Java:

| Java | NestJS |
|------|--------|
| `jdbc:h2:mem:regdb` | `new RegistryRepository(':memory:')` |
| `repo.initSchema()` | `CREATE TABLE IF NOT EXISTS registry (...)` |
| `repo.deleteAll()` | `DELETE FROM registry` |

## Tests implementados

Ver [`registry.spec.ts`](https://github.com/llipiterdev/registry/blob/main/src/application/usecase/registry.spec.ts):

- `shouldRegisterValidPerson` — persiste y verifica con `existsById` + `findById`
- `shouldReturnDuplicatedWhenIdExists` — consulta BD para detectar duplicado
- `shouldReturnUnderageWhenPersonIsMinor` — no persiste menores
- `shouldReturnDeadWhenPersonIsNotAlive` — no persiste fallecidos

## Ejecución

```bash
npm test -- registry.spec.ts
```

> **Nota para el Wiki:** adjuntar captura de la terminal con los 4 tests en verde.

