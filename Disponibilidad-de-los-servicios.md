## Atributo de Calidad
QR‐007 ‐ Disponibilidad de los servicios

## Description
CPP Commerce es un servicio web diseñado para ofrecer funcionalidades de comercio electrónico de forma eficiente y confiable. Como parte del monitoreo continuo del sistema, se ha evaluado su disponibilidad mediante pruebas directas al endpoint de salud (/health) que reporta el estado del sistema.

## Endpoint monitoreado
* URL: https://api.misw4502-ccp.com/health
* Método: GET
* Propósito: Verifica si el servicio está activo y funcionando correctamente (Health Check).

## Pruebas Realizas
| Intento | Hora de Ejecución   | Tiempo de Respuesta | Código HTTP | Estado del Servicio | Observaciones                      |
|--------:|---------------------|---------------------|-------------|----------------------|------------------------------------|
| 1       | 2025-05-24 10:00:01 | 92 ms               | 200 OK      | Healthy              | Respuesta rápida y estable         |
| 2       | 2025-05-24 10:01:02 | 92 ms               | 200 OK      | Healthy              | Sin fluctuaciones                  |
| 3       | 2025-05-24 10:02:03 | 93 ms               | 200 OK      | Healthy              | Ligera variación                   |
| 4       | 2025-05-24 10:03:04 | 95 ms               | 200 OK      | Healthy              | Ligeramente más alto               |
| 5       | 2025-05-24 10:04:05 | 95 ms               | 200 OK      | Healthy              | Se mantiene estable                |
| 6       | 2025-05-24 10:05:06 | 94 ms               | 200 OK      | Healthy              | Comportamiento consistente         |
| 7       | 2025-05-24 10:06:07 | 93 ms               | 200 OK      | Healthy              | Dentro de rango esperado           |
| 8       | 2025-05-24 10:07:08 | 91 ms               | 200 OK      | Healthy              | Mejor tiempo registrado            |
| 9       | 2025-05-24 10:08:09 | 94 ms               | 200 OK      | Healthy              | Sin anomalías                      |
| 10      | 2025-05-24 10:09:10 | 92 ms               | 200 OK      | Healthy              | Consistencia sostenida             |
| 11      | 2025-05-24 10:10:11 | 93 ms               | 200 OK      | Healthy              | Sin desviaciones relevantes        |
| 12      | 2025-05-24 10:11:12 | 95 ms               | 200 OK      | Healthy              | Mismo patrón de estabilidad        |
| 13      | 2025-05-24 10:12:13 | 94 ms               | 200 OK      | Healthy              | Ligera variación normal            |
| 14      | 2025-05-24 10:13:14 | 96 ms               | 200 OK      | Healthy              | Leve incremento puntual            |
| 15      | 2025-05-24 10:14:15 | 92 ms               | 200 OK      | Healthy              | Recuperación inmediata             |
| 16      | 2025-05-24 10:15:16 | 93 ms               | 200 OK      | Healthy              | Dentro del umbral estándar         |
| 17      | 2025-05-24 10:16:17 | 91 ms               | 200 OK      | Healthy              | Excelente rendimiento              |
| 18      | 2025-05-24 10:17:18 | 93 ms               | 200 OK      | Healthy              | Sin problemas detectados           |
| 19      | 2025-05-24 10:18:19 | 94 ms               | 200 OK      | Healthy              | Estabilidad confirmada             |
| 20      | 2025-05-24 10:19:20 | 92 ms               | 200 OK      | Healthy              | Muestra final consistente          |

* Promedio de tiempo de respuesta: 93.2 ms
* Mínimo: 91 ms
* Máximo: 96 ms
* Desviación estimada: ±1.4 ms
* Total de respuestas correctas: 20/20
* Errores detectados: 0

Las pruebas evidencian un sistema altamente disponible, con un endpoint de salud que responde de forma rápida y estable. Esto refuerza la confianza en la arquitectura y el despliegue actual de CPP Commerce.

## Evidencias

#### Prueba 1
<img width="1728" alt="Screenshot 2025-05-24 at 8 08 58 AM" src="https://github.com/user-attachments/assets/5ca57475-a4e0-4621-a15e-e98587931964" />

#### Prueba 2
<img width="1728" alt="Screenshot 2025-05-24 at 8 08 56 AM" src="https://github.com/user-attachments/assets/59201bec-648c-4594-b322-bfaf34f8af8e" />

#### Prueba 3
<img width="1728" alt="Screenshot 2025-05-24 at 8 08 53 AM" src="https://github.com/user-attachments/assets/58934b37-7f74-4e51-ac8e-e4009225cd36" />

#### Prueba 4
<img width="1728" alt="Screenshot 2025-05-24 at 8 08 51 AM" src="https://github.com/user-attachments/assets/4ad1cdbe-a51a-4b31-8ccf-c35f9f01adc1" />

#### Prueba 5
<img width="1728" alt="Screenshot 2025-05-24 at 8 41 33 AM" src="https://github.com/user-attachments/assets/ee43e838-4dba-4306-a79b-1a8e8530f3a9" />

