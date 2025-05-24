# QR-S006 - Control de acceso a recursos

## Descripción

**Escenario de Calidad**: Protección contra el acceso de datos no autorizados, ya sea accidental o deliberadamente

**Requisito asociado**: Rechazo a peticiones que no sea autorizadas por el rol.

## Atributo de calidad

- Confidencialidad

## Historia de Arquitectura

[QR-C001 - Actualización de productos por el rol Director](https://uniandes-team-nori71ka.atlassian.net/browse/CCPA-42)

El sistema solo permite que un usuario de rol DIRECTOR puedad modificar los productos previamente por cualquier usuario con rol Director.

## Resultados

**RESULTADO DE ATRIBUTO DE CALIDAD:** _**APROBADO**_

## Registro de resultados y análisis

### Inicio de sesión DIRECTOR

<img width="1066" alt="image" src="https://github.com/user-attachments/assets/c45a0984-206f-4a39-81a4-9d8ed89d6977" />

### Obtener la información de un producto previamente creado

<img width="1079" alt="image" src="https://github.com/user-attachments/assets/55ab30f2-45f0-43df-9aba-c337ab7bf210" />

### Edición del producto 

<img width="1071" alt="image" src="https://github.com/user-attachments/assets/77871a7b-39df-49a5-88d4-1e6dc3ea3a9b" />

### Inicio de sesión CLIENTE (Rol diferente a DIRECTOR)

<img width="1079" alt="image" src="https://github.com/user-attachments/assets/ea68ad8a-6716-45f2-9389-0dc31469d18e" />

### Obtener información de un producto (Exitoso)

<img width="1070" alt="image" src="https://github.com/user-attachments/assets/ada8c24a-f5b4-47a9-ba89-de3d94d3e23d" />

### Editar producto (Fallido)

<img width="1080" alt="image" src="https://github.com/user-attachments/assets/475c2d2c-a638-4f52-835d-3818d1d6cce8" />


## Análisis de resultados.

### Caso 1: Compra realizada por cliente

- 100% de la transacción completada
- Transacción: Exitosa
- Tiempo de realización: 286 milisegundos

La realización de la compra fue EXITOSA para el rol CLIENTE, el cual está autorizado para realizar dicha compra, y la respuesta se produjo en menos de 1 segundo.

Resultado: Aprobado.

### Caso 2: Compra realizada por rol diferente a CLIENTE/VENDEDOR

- 0% de la transacción completada
- 100% de la transacción denegada
- Transacción: Inválida
- Tiempo de realización: 93 milisegundos

La realización de la compra fue **INVÁLIDA** para el rol DIRECTIVO, el cual no está autorizado para realizar dicha compra, y la respuesta se produjo en menos de 1 segundo.

Resultado: Aprobado.




