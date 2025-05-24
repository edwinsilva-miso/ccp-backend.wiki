# QR-S006 - Control de acceso a recursos

## Descripción

**Escenario de Calidad**: Control de accesos a recursos

**Requisito asociado**: Detección temprana de operaciones sospechosas.

## Atributo de calidad

- Seguridad

## Historia de Arquitectura

[QR-C001 - Actualización de productos por el rol Director](https://uniandes-team-nori71ka.atlassian.net/browse/CCPA-42)

Como director de seguridad, cuando un usuario con rol diferente a CLIENTE o VENDEDOR intenta realizar una compra mientras el sistema esté en operación normal, quiero que se invalide la acción y no se ejecute ninguna compra.

## Resultados

**RESULTADO DE ATRIBUTO DE CALIDAD:** _**APROBADO**_

## Registro de resultados y análisis

### Inicio de sesión CLIENTE (Tendero)

<img width="1585" alt="atributo_2_login_cliente" src="https://github.com/user-attachments/assets/2a7df8cb-f697-4d18-ad17-53dc533257ae" />

### Compra realizada para CLIENTE

<img width="1585" alt="atributo_2_compra_autorizada" src="https://github.com/user-attachments/assets/e5b6e3a8-7160-4fd4-92e2-99fdad7d11bb" />

### Inicio de sesión DIRECTIVO (Rol diferente a CLIENTE/VENDEDOR)

<img width="1585" alt="atributo_2_login_directivo" src="https://github.com/user-attachments/assets/e82616dc-c371-4511-9987-fcbd3dd310f9" />

### Compra inválida por rol no autorizado

<img width="1585" alt="atributo_2_compra_invalida" src="https://github.com/user-attachments/assets/b4eaf60a-2fbc-4e61-a2e1-6fd8bb1410ed" />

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




