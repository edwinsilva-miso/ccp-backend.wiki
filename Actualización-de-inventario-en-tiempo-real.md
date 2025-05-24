# QR-I006 - Actualización de inventario en tiempo real

## Descripción

**Escenario de Calidad**: Actualización de inventario en tiempo real

**Requisito asociado**: Actualización de inventario en tiempo real durante una compra de un producto.

## Atributo de calidad

- Integridad

## Historia de Arquitectura

[QR-S006 - Control de acceso a recursos](https://uniandes-team-nori71ka.atlassian.net/browse/CCPA-40)

Como comprador, cuando realizo una compra de un producto con un número de stock disponible, quiero que se actualice el inventario en tiempo real sin afectar la operación normal ni las transacciones en curso.

## Resultados

**RESULTADO DE ATRIBUTO:** _**APROBADO**_

## Registro de resultados y análisis

### Inicio de sesión usuario CLIENTE (Vendedor)

<img width="1457" alt="atributo_1_login" src="https://github.com/user-attachments/assets/000681dd-d9f4-4046-90e5-8804c7f60400" />

### Verificación de stock actual previo a venta

**Producto 1**

<img width="1526" alt="atributo_1_producto1_pre" src="https://github.com/user-attachments/assets/b4c43458-1d80-43f2-8634-bd832c464cff" />

**Producto 2**

<img width="1526" alt="atributo_1_producto2_pre" src="https://github.com/user-attachments/assets/c5d88881-722a-49d6-b4be-0737933b701c" />

## Realización de compra

<img width="1575" alt="atributo_1_compra1" src="https://github.com/user-attachments/assets/8d1985b2-77c7-4c3c-a784-106894c85ddc" />

### Verificación de stock

**Producto 1**

<img width="1575" alt="atributo_1_producto1_post" src="https://github.com/user-attachments/assets/627df2c3-6dc1-4aff-98fc-d0f04f120795" />

**Producto 2**

<img width="1575" alt="atributo_1_producto2_post" src="https://github.com/user-attachments/assets/412be4fd-36ac-42ba-a796-fc0735224418" />

### Verificación en base de datos

<img width="1425" alt="atributo_1_db_check" src="https://github.com/user-attachments/assets/5c1f8413-b689-4acf-a3e3-858d7cfcee2e" />

## Análisis de resultados

Basados en los tiempos de respuesta en la realización de la compra (_**132.13 milisegundos**_) y la consulta de productos post compra (_**70 milisegundos en promedio**_) se da por cumplido el tiempo límite de respuesta óptima.

Asimismo, el resultado de la actualización de productos muestra disminución en **1 unidad de Producto 1**, y de **2 unidades en Producto 2**, se da por cumplido el factor de actualización de stock en tiempo real.






