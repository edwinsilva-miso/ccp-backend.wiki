# Escenario de Calidad: Latencia general de los componentes del sistema

## Historia de Arquitectura

Como usuario final, Quiero ingresar a la pagina web de forma rapida incluso en momentos donde la demanda se duplique, Para tener una experiencia ágil y eficiente al interactuar con la aplicación.

ID | QR-E0001
-- | --
Atributo de calidad | Escalabilidad
Versión | 1.0
Fuente | Equipo de Arquitectura
Estímulo | Se duplica el tráfico de usuarios en horas pico
Artefacto | Aplicación web
Ambiente | Producción, desplegada en Google Cloud Run
Respuesta | El sistema incrementa temporalmente el número de instancias según la demanda y la cuota asignada
Medida de la respuesta | El sistema debe soportar al menos el doble del tráfico promedio diario sin caída de servicio, manteniendo un tiempo de respuesta menor a 1 segundo en el 90% de las solicitudes

## Tacticas Aplicadas

- Establecer un numero razonable de instancias a escalar por parte de cloud run
- En caso de ser necesario se puede incrementar facilmente el numero de instancias con la edicion del "deployment definition" que tiene el artefacto desplegado en la nube

## Evidencia

![image](https://github.com/user-attachments/assets/8924317a-272d-465a-9022-248483caed72)


