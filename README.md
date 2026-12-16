# archivos-sapi

System API que administra los archivos de conciliación. Recibe solicitudes de PAPI para iniciar un archivo, agregar bloques de contenido y finalizarlo.

## 1. Requisitos

- Anypoint Studio con Mule Runtime **4.11.0 EE**.
- JDK **17**.
- Maven.
- Directorio de salida local con permisos de escritura, o servidor FTP accesible si se utiliza entrega FTP.
- Propiedades del ambiente correctamente cargadas.
- configurar el ambiente ${mule.env} y el ${mule.key} en variables de entorno

## 2. Configuración local

Verificar el YAML real y los placeholders utilizados por el proyecto. Si se utiliza FTP, configurar host, puerto, usuario, contraseña, directorio remoto y cualquier parámetro de conexión requerido por el conector.

No guardar contraseñas FTP en texto plano ni subirlas al repositorio.

## 3. Endpoint y operaciones

| Método | Ruta local de referencia | Función |
|---|---|---|
| POST | `http://localhost:8083/api/archivos` | Ejecuta una operación sobre un archivo. |

Operaciones soportadas por el flujo:
- `INICIAR`: prepara/crea el archivo y aplica la política de reemplazo configurada.
- `AGREGAR`: agrega el bloque recibido al archivo.
- `FINALIZAR`: completa y cierra el archivo; según el modo de entrega puede moverlo al destino final.

Consultar el RAML publicado en Anypoint Exchange para el esquema exacto de los mensajes.

## 4. Modo local

1. Configurar `entrega.tipo` con el valor `local`.
2. Configurar la ruta de salida.
3. Verificar que el usuario que ejecuta Anypoint Studio tenga permisos de escritura.
4. Iniciar la aplicación.
5. Ejecutar una conciliación desde PAPI.
6. Verificar el archivo principal y, cuando aplique, el archivo de rechazos.

En Windows, confirmar que la ruta resuelta exista y que el proceso pueda crear carpetas/archivos.

## 5. Modo FTP

1. Configurar `entrega.tipo` con el valor `ftp`.
2. Completar los parámetros de conexión FTP en las propiedades del ambiente.
3. Verificar conectividad desde la máquina/runtime.
4. Confirmar que el usuario FTP tenga permisos para crear, escribir y mover/renombrar archivos en el directorio configurado.
5. Probar primero con un archivo pequeño antes de ejecutar el volumen completo.

Los nombres de las propiedades FTP deben corresponder con los placeholders reales del proyecto.

## 6. Ejecución desde Anypoint Studio

1. Importar el proyecto.
2. Asociar Mule Runtime 4.11.0 EE.
3. Configurar JDK 17.
4. Revisar propiedades de entrega y listener HTTP.
5. Ejecutar **Run As → Mule Application**.
6. Confirmar que el listener inició en el puerto `8083`.

## 7. Ejecución de pruebas

Desde la raíz del proyecto:

```bash
mvn clean test "-Dmule.env=local" "-Dmule.key={key}"
```

Revisar el resultado MUnit y el reporte de cobertura. Las pruebas que escriben archivos deben utilizar una ruta temporal/de pruebas y limpiar los artefactos cuando corresponda.

## 8. Integración con PAPI

En local, PAPI utiliza como referencia:
- Host: `localhost`
- Puerto: `8083`
- Path: `/api/archivos`

En despliegues distribuidos, sustituir `localhost` por la URL accesible desde PAPI. No asumir que el disco local de una réplica cloud es persistente; para archivos que deban conservarse o entregarse, utilizar un almacenamiento o servidor externo persistente.

## 9. Trazabilidad y seguridad

Los logs de solicitud deben incluir:
- `correlationId`
- `idEjecucion`
- proveedor
- operación
- nombre de archivo
- tipo de entrega

No registrar el contenido completo del archivo, MSISDN, credenciales ni secretos. El mismo `correlationId` debe poder seguirse desde PAPI hasta esta API.
