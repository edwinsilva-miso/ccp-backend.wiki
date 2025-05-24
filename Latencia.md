# Escenario de Calidad: Latencia general de los componentes del sistema

## Historia de Arquitectura

Como usuario final,
Quiero que las solicitudes que realizo al sistema obtengan una respuesta en menos de 300 ms,
Para tener una experiencia ágil y eficiente al interactuar con la aplicación.

## Ficha de Especificación

ID | QR-L001
-- | --
Atributo de calidad | Latencia
Versión | 1.0
Fuente | Equipo de Arquitectura
Estímulo | Un usuario final realiza una solicitud a través de la interfaz web
Artefacto | Sistema
Ambiente | Producción
Respuesta | El sistema procesa la solicitud y retorna una respuesta al usuario
Medida de la respuesta | El tiempo de respuesta end-to-end para el 95% de las solicitudes debe ser menor a 300 ms

## Tacticas Aplicadas

- El Cluster creado tiene sus nodos desplegados en la misma region y zona para favorecer la latencia
- Los entry points a la aplicacion son 2 bffs que reciben requests de dispositivos mobile y navegadores web respectivamente

## Evidencia

![image](https://github.com/user-attachments/assets/693cdcaa-7ef8-48b3-8c6d-88af4d697070)

![image](https://github.com/user-attachments/assets/256ff537-3907-4915-9638-30e6460ac07a)

![image](https://github.com/user-attachments/assets/b79766a6-24ef-4675-9869-3b0e7cfa80d7)





