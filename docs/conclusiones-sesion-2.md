# Parte 0
# Parte 0 - ITEM 5
root@67fdc6eee204:/work# make test
cd services/incidents && uv run pytest
Using CPython 3.12.16 interpreter at: /usr/local/bin/python3
Creating virtual environment at: .venv
      Built pager-incidents @ file:///work/services/incidents
Installed 36 packages in 583ms
..................................................................................                                                                   [100%]
82 passed in 4.46s
cd services/catalog && npm test

> pager-catalog@0.1.0 test
> vitest run


 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

 ✓ tests/services.test.ts (11 tests) 167ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/shifts.test.ts (17 tests) 191ms

 Test Files  2 passed (2)
      Tests  28 passed (28)
   Start at  16:44:27
   Duration  1.52s (transform 55%, import 27%, tests 16%, worker 1%)

cd services/notifications && go test ./...
ok      github.com/lnds/pager/services/notifications    0.011s

# Parte 0 - ITEM 6
root@67fdc6eee204:/work# tarea/mutar.sh services/catalog/src/shifts.ts
SOBREVIVE  línea 8    «<=» por «<»
SOBREVIVE  línea 8    «<» por «<=»
MUERTO     línea 8    «&&» por «||»
SOBREVIVE  línea 20   «<» por «<=»
SOBREVIVE  línea 20   «&&» por «||»

Mutantes: 5   muertos: 1   sobreviven: 4   puntaje: 20 %

# Parte 0 - ITEM 7
root@67fdc6eee204:/work# cd /work/services/catalog && npm run coverage

> pager-catalog@0.1.0 coverage
> vitest run --coverage


 RUN  v5.0.3 /work/services/catalog
      Coverage enabled with v8

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 126ms
 ✓ tests/shifts.test.ts (17 tests) 167ms

 Test Files  2 passed (2)
      Tests  28 passed (28)
   Start at  18:13:39
   Duration  1.26s (transform 39%, import 36%, tests 21%, worker 5%)

 % Coverage report from v8
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
All files             |   65.74 |       50 |    62.5 |   66.14 |
 app.ts               |    82.6 |    59.32 |      80 |   83.96 | 71,87,102,106-107,116-117,159,163-164,174,179-182,205-206
 domain.ts            |     100 |      100 |     100 |     100 |
 json.ts              |      50 |      100 |      50 |      50 | 8
 memory-repository.ts |   82.97 |       44 |      88 |   88.23 | 38-41,59
 repository.ts        |       0 |        0 |       0 |       0 | 26-133
 server.ts            |       0 |        0 |       0 |       0 | 6-22
 shifts.ts            |      80 |      100 |      80 |      80 | 15
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
root@67fdc6eee204:/work/services/catalog#


# Parte 1
# Parte 1 - ITEM 1
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply tarea/01-prueba-que-falla.patch
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git diff --stat
 services/catalog/tests/shifts.test.ts | 4 ++++
 1 file changed, 4 insertions(+)


# Parte 1 - ITEM 2
# INI TERMINAL
root@67fdc6eee204:/work# cd /work/services/catalog && npm test

> pager-catalog@0.1.0 test
> vitest run


 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 211ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ❯ tests/shifts.test.ts (18 tests | 1 failed) 273ms
   ❯ isActiveOn (3)
     ✓ cubre un día intermedio 8ms
     ✓ no cubre un día anterior al turno 1ms
     × cubre el último día del turno 21ms
   ✓ currentShift (2)
     ✓ devuelve undefined si no hay turnos 2ms
     ✓ elige el turno vigente 1ms
   ✓ overlaps (1)
     ✓ detecta turnos que se cruzan 1ms
   ✓ POST /shifts (5)
     ✓ crea un turno 102ms
     ✓ responde 404 si el servicio no existe 7ms
     ✓ rechaza un correo inválido 11ms
     ✓ rechaza una fecha mal formada 8ms
     ✓ rechaza un turno que se cruza con el vigente 13ms
   ✓ GET /shifts (2)
     ✓ lista los turnos 12ms
     ✓ filtra por servicio 12ms
   ✓ GET /shifts/current/:serviceId (2)
     ✓ devuelve quien está de guardia hoy 17ms
     ✓ responde 404 si nadie está de guardia 9ms
   ✓ PUT /shifts/:id (3)
     ✓ cambia la persona del turno 23ms
     ✓ rechaza fechas invertidas 10ms
     ✓ responde 404 si el turno no existe 4ms

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯

 FAIL  tests/shifts.test.ts > isActiveOn > cubre el último día del turno
AssertionError: expected false to be true // Object.is equality

- Expected
+ Received

- true
+ false

 ❯ tests/shifts.test.ts:24:45
     22|
     23|   it("cubre el último día del turno", () => {
     24|     expect(isActiveOn(shift, "2026-10-31")).toBe(true);
       |                                             ^
     25|   });
     26| });

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯


 Test Files  1 failed | 1 passed (2)
      Tests  1 failed | 28 passed (29)
   Start at  21:12:34
   Duration  1.32s (transform 39%, import 36%, tests 24%, worker 1%)
# FIN TERMINAL

# Parte 1 - ITEM 3
Se creó un Pull Request desde la rama "tarea-2" hacia "main".

Anotamos los resultados del CI:
- "catalog-service": rojo, falló.
- "integration": gris, omitido (skipped).
- "incidents-service": verde, exitoso.
- "notifications-service": verde, exitoso.

El job que falla es "catalog-service".




# Parte 1 - ITEM 4 - arreglar formato
Prueba que falla:

- Archivo: "tests/shifts.test.ts"
- Grupo: "isActiveOn"
- Prueba: "cubre el último día del turno"

Resultado esperado:
"true"

Resultado obtenido:
"false"

Resumen de pruebas:
- 1 prueba falló.
- 28 pruebas pasaron.
- Total: 29 pruebas.

El fallo ocurre en:

"tests/shifts.test.ts:24"

La validación es:

"expect(isActiveOn(shift, "2026-10-31")).toBe(true);"

La función isActiveOn(...) está tratando el último día del turno como si no perteneciera al rango. 
Es probable que ocurra algo como:
date < endDate

y deberia considerar el último día:
date <= endDate


# Parte 1 - ITEM 5 (Aplicamos el parche)
  # ACA COPIAMOS LA SALIDA DEL TERMINAL
  # INI TERMINAL
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply tarea/02-correccion.patch
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git diff
diff --git a/services/catalog/src/shifts.ts b/services/catalog/src/shifts.ts
index 0986459..81d8658 100644
--- a/services/catalog/src/shifts.ts
+++ b/services/catalog/src/shifts.ts
@@ -5,7 +5,7 @@ import type { Shift } from "./domain.js";
  * comparar como texto porque el orden lexicográfico coincide con el cronológico.
  */
 export function isActiveOn(shift: Shift, day: string): boolean {
-  return shift.start_date <= day && day < shift.end_date;
+  return shift.start_date <= day && day <= shift.end_date;
 }

 /** El turno vigente en `day`; si hay más de uno, el que se registró primero. */
# FIN TERMINAL

# EXPLICACION
Se aplicó el parche "tarea/02-correccion.patch".

El cambio realizado fue en la función "isActiveOn" del archivo
"services/catalog/src/shifts.ts".

Antes se estaba validando el fin del turno con:
`day < shift.end_date`
y se corrigió por lo siguiente:
`day <= shift.end_date`

Podemos analizar que el último día del turno también se considera como un día activo.

# Parte 1 - ITEM 6
# INI TERMINAL
root@67fdc6eee204:/work/services/catalog# npm test

> pager-catalog@0.1.0 test
> vitest run


 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 260ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/shifts.test.ts (18 tests) 297ms

 Test Files  2 passed (2)
      Tests  29 passed (29)
   Start at  10:00:46
   Duration  2.14s (transform 43%, import 38%, tests 18%, worker 1%)

root@67fdc6eee204:/work/services/catalog#
# FIN TERMINAL

# EXPLICACION
Después de aplicar la corrección se ejecutaron nuevamente las pruebas con "npm test".

Antes:
- 1 prueba fallaba.
- 28 pruebas pasaban.
- La prueba fallida era: `isActiveOn > cubre el último día del turno`.

Después:
- 29 pruebas pasan.
- 0 pruebas fallan.
- 2 archivos de pruebas pasan correctamente.
La corrección permitió que el último día del turno sea considerado como parte válida del rango.

# Parte 2

# Parte 3

# Parte 4

# Parte 5

# Parte 6
