# TC-040 - Race condition: nomina calculada durante sesion de edicion

## Resumen

- HU asociada: HU-02 - Correccion de datos del empleado
- ID del caso: TC-040
- Prioridad: Media
- Tipo: Exploratorio de concurrencia
- Objetivo: Validar el comportamiento del sistema cuando un administrador edita un empleado y, en paralelo, ese empleado entra al proceso de nomina.

## Precondiciones

1. Existe un empleado registrado en el sistema.
2. El formulario de edicion del empleado esta abierto en la interfaz.
3. Existe otra sesion disponible para ejecutar el calculo de nomina.

## Datos de prueba

- Empleado: Matias Test Manual
- employeeId: 239
- Estado inicial esperado: contractType = FULL_TIME, grossSalary = 3000.00
- Cambio intentado durante la edicion: contractType = PROFESSIONAL_SERVICES

## Pasos de ejecucion

1. Abrir el formulario de edicion del empleado y dejarlo abierto sin guardar.
2. Desde otra sesion ejecutar el calculo de nomina del mismo empleado.
3. Volver al formulario de edicion.
4. Guardar los cambios del empleado.
5. Consultar el estado final del empleado.
6. Consultar la ultima nomina generada del empleado.

## Resultado esperado

1. El sistema debe bloquear el guardado si la nomina ya fue calculada durante la sesion de edicion.
2. El sistema debe responder con un error de negocio claro, por ejemplo HTTP 403 o HTTP 409.
3. El empleado y su contrato no deben modificarse despues del calculo.
4. Los datos del empleado y la nomina deben permanecer consistentes.

## Resultado observado

1. El sistema permitio guardar cambios y mostro mensaje de exito en la interfaz.
2. El empleado quedo actualizado con contractType = PROFESSIONAL_SERVICES.
3. La nomina persistida quedo con contractType = FULL_TIME.
4. Se evidencio una condicion de carrera y una inconsistencia de datos entre empleado y nomina.

## Evidencia tecnica

- Nomina consultada: GET http://localhost:8082/api/v1/payroll/employee/239
- Empleado consultado: GET http://localhost:8081/api/v1/employees/239

### Respuesta observada de la nomina

```json
{
  "id": 142,
  "employeeId": 239,
  "employeeName": "Matias Test Manual",
  "contractType": "FULL_TIME",
  "grossSalary": 3000.00,
  "deductionPercentage": 9.45,
  "deductionAmount": 283.50,
  "bonusPercentage": 8.33,
  "bonusAmount": 249.90,
  "netSalary": 2966.40,
  "confirmed": false,
  "createdAt": "2026-04-09T07:31:56.245315",
  "updatedAt": "2026-04-09T07:31:56.245315"
}
```

### Respuesta observada del empleado

```json
{
  "id": 239,
  "name": "Matias Test Manual",
  "grossSalary": 3000.00,
  "createdAt": "2026-04-09T07:22:42.812247",
  "activeContract": {
    "id": 239,
    "contractType": "PROFESSIONAL_SERVICES",
    "startDate": "2026-04-09",
    "endDate": null
  }
}
```

## Gherkin

```gherkin
#language: es
Caracteristica: Bloqueo de edicion cuando el empleado entra a nomina

  @edge-case @concurrencia @alto-impacto
  Escenario: La nomina se calcula mientras el administrador edita al empleado
    Dado que existe un empleado registrado con datos vigentes
    Y que el administrador tiene abierto el formulario de edicion de ese empleado
    Cuando otro proceso calcula la nomina del mismo empleado durante esa sesion
    Y el administrador intenta guardar los cambios
    Entonces el sistema debe bloquear la edicion
    Y debe informar que el empleado ya entro al proceso de nomina
    Y no debe modificar los datos del empleado
    Y la nomina persistida debe mantenerse consistente con los datos validos del momento del calculo
```

## Conclusion

El escenario exploratorio detecto un defecto real de concurrencia. El sistema no impidio la actualizacion del empleado despues del calculo de nomina y dejo datos inconsistentes entre el estado actual del empleado y la nomina persistida.