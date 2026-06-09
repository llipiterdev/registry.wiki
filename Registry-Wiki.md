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

## Evidencia de ejecución

![Pruebas de integración — terminal con tests en verde](https://github.com/llipiterdev/registry/raw/main/docs/img/image-1.png)


# Pruebas con mocks (Jest)

Equivalente a Mockito en el taller Java. Archivo: [`registry-with-mock.spec.ts`](https://github.com/llipiterdev/registry/blob/main/src/application/usecase/registry-with-mock.spec.ts)

## Ejemplos

### `when(...).thenReturn(...)` → `mockReturnValue`

```typescript
repo.existsById.mockReturnValue(true);
```

### `verify(..., never()).save(...)` → `not.toHaveBeenCalled`

```typescript
expect(repo.save).not.toHaveBeenCalled();
```

### `verify(repo).save(...)` → `toHaveBeenCalledWith`

```typescript
expect(repo.save).toHaveBeenCalledWith(200, 'Carlos', 25, true);
```

### `when(save).thenThrow(...)` → `mockImplementation`

```typescript
repo.save.mockImplementation(() => {
  throw new Error('SQLITE_CONSTRAINT');
});
expect(() => registry.registerVoter(person)).toThrow(RegistryPersistenceException);
```

## Tests implementados

| Test | Propósito |
|------|-----------|
| `shouldReturnDuplicatedWhenRepoSaysExists` | Mock indica ID existente → `DUPLICATED`, sin `save` |
| `shouldCallSaveWhenPersonIsValid` | Mock permite registro → `VALID`, verifica `save` |
| `shouldThrowPersistenceExceptionWhenSaveFails` | Mock falla en `save` → excepción de persistencia |

## Ejecución

```bash
npm test -- registry-with-mock.spec.ts
```


# Pruebas de sistema (HTTP)

Archivo: [`registry.controller.e2e-spec.ts`](https://github.com/llipiterdev/registry/blob/main/test/delivery/rest/registry.controller.e2e-spec.ts)

## Escenarios

| Escenario | Request | Status | Body |
|-----------|---------|--------|------|
| Registro exitoso | JSON válido | 200 | `VALID` |
| Género inválido | `"gender": "INVALIDO"` | 400 | `Género inválido: INVALIDO` |
| Fallo de persistencia | Mock de repo que falla en save | 500 | `Persistencia: ...` |

## Ejemplo curl (registro exitoso)

```bash
curl -X POST http://localhost:3000/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}'
```

Respuesta:

```text
VALID
```

## Ejecución de pruebas

```bash
npm run test:e2e
```

## Evidencia de ejecución

![Pruebas de sistema HTTP — terminal e2e](https://github.com/llipiterdev/registry/raw/main/docs/img/image-1.png)

![Pruebas de sistema HTTP — Postman](https://github.com/llipiterdev/registry/raw/main/docs/img/image-3.png)

## Equivalencia Java

| Java | NestJS |
|------|--------|
| `@SpringBootTest(webEnvironment = RANDOM_PORT)` | `Test.createTestingModule` + `app.init()` |
| `TestRestTemplate.postForEntity("/register", ...)` | `request(app.getHttpServer()).post('/register')` |
| `@TestConfiguration` con beans H2 | `useFactory` con `RegistryRepository(':memory:')` |


# Resultados y cobertura

## Generar reporte

Equivalente a JaCoCo del taller Java:

```bash
npm run test:cov
```

Reporte HTML en: `coverage/lcov-report/index.html`

## Umbrales configurados

| Ámbito | Mínimo |
|--------|--------|
| Global | ≥ 80% líneas |
| `src/application/` | ≥ 70% líneas |
| `src/delivery/` | ≥ 70% líneas |

## Clases con menor cobertura (típico)

| Clase | Motivo |
|-------|--------|
| `main.ts` | Bootstrap de la app; no se ejecuta en tests unitarios |
| `app.module.ts` / `registry.module.ts` | Solo declaraciones de módulo |
| `registry.config.ts` | Providers de producción; cubiertos indirectamente por e2e |

## Comando equivalente a `mvn verify`

```bash
npm run verify
```

Ejecuta: build + tests unitarios/integración + tests e2e + cobertura con umbrales.

## Evidencia del reporte

![Reporte de cobertura](https://github.com/llipiterdev/registry/raw/main/docs/img/image-3.png)


# Conclusiones técnicas

## Capas más difíciles de probar

La capa que más trabajo me dio fue **delivery**. En principio parecía simple — un solo endpoint `POST /register` — pero en cuanto empecé a probar con supertest salieron cosas que en las pruebas del caso de uso no se ven. El ejemplo más claro fue el código HTTP: el registro funcionaba bien (`VALID` en el body), pero el test fallaba porque NestJS devuelve `201` en POST por defecto y yo esperaba `200` como en el taller Java. Eso no lo iba a encontrar probando solo `Registry.registerVoter()`.

El **filtro de excepciones** también me sumó complejidad. Cuando mandaba un género inválido, la lógica fallaba pero el cliente recibía un 500 genérico. Tuve que pensar qué error corresponde a qué status (400 vs 500) y escribir tests aparte para el filtro, no solo para el controller.

En **infrastructure**, SQLite en memoria fue sencillo de configurar, pero tuve que ser consistente con el `beforeEach`: `initSchema()` y `deleteAll()` en cada test. Si se me olvidaba el `deleteAll()`, el test de duplicados fallaba de forma intermitente y me costaba un rato darme cuenta de que era data sucia, no un bug de lógica.

## Mocks vs base de datos en memoria

Al principio quise usar mocks para todo porque van más rápido. Eso sirve para la lógica pura — por ejemplo, verificar que si `existsById` devuelve `true`, nunca se llama a `save`. Pero cuando simulas el repositorio no te enteras de si el SQL está mal escrito o si la tabla no tiene la columna que crees.

Con SQLite en memoria confirmé cosas que el mock no cubre: que después de un `VALID` el registro realmente queda en la BD, y que en `UNDERAGE` o `DEAD` no se persiste nada. Mi conclusión práctica fue usar mocks para reglas de negocio aisladas e integración con BD para los flujos que terminan en `save`.

## Mejoras que haría al diseño

Si tuviera que refactorizar, movería la conversión de `PersonDto` a `Person` fuera del controller — algo tipo un mapper — para no mezclar parseo de género con la responsabilidad HTTP. También agregaría validación con `class-validator` en el DTO; ahora un JSON incompleto no siempre responde como yo esperaría.

Para facilitar las pruebas de sistema, separaría la configuración del repositorio de producción (`registry.config.ts`) de la de test. En los e2e ya overrideo el provider, pero con un módulo de test dedicado quedaría más claro qué se usa en cada contexto.

## Integración continua

En el taller Java todo se resume en `mvn verify`. Lo adapté a `npm run verify`: compila, corre unitarias/integración, e2e y revisa cobertura. Tener un solo comando me da confianza antes de subir cambios.

Los dos defectos que documenté en `defectos.md` los encontré justamente por tener tests automatizados — no los vi probando manualmente con curl. Eso me convenció de que aunque cueste montar supertest y los mocks al inicio, después pagan solos.

## Aprendizajes generales

Adaptar el módulo de Java/Spring a NestJS me obligó a entender la arquitectura limpia más allá de la sintaxis. Los puertos, casos de uso y repositorio se traducen bien, pero el framework cambia cómo inyectas dependencias y cómo respondes por HTTP. La parte de testing es la misma idea: AAA, separar tipos de prueba, no mezclar mocks con BD cuando quieres verificar persistencia real.

Lo que más valoro del taller es la matriz de pruebas — tener claro qué caso cubre qué test evita duplicar escenarios o dejar huecos (como cuando casi se me olvida el caso `DEAD`).

## Referencias del proyecto

- Matriz de pruebas: [`matriz-pruebas.md`](https://github.com/llipiterdev/registry/blob/main/docs/matriz-pruebas.md)
- Defectos registrados: [`defectos.md`](https://github.com/llipiterdev/registry/blob/main/defectos.md)

