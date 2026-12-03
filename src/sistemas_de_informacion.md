# Sistemas de información, IT

## Algunas entidades habituales

### Sistemas e infraestructura

#### Aplicación o Sistema
- Responsable funcional (el departamento usuario). Proveedor. Versión. Contrato de soporte.

Ver [lista de las aplicaciones y sistemas habituales](#apéndice-algunos-softwares-habituales)

#### Integración
- Qué datos pasan de qué sistema a cuál. Cuándo (en tiempo real, cada noche...). Cómo (EDI, servicios web, ficheros). Responsable.

Es la versión técnica del mapa de flujos que se describe en este libro. Si no está documentada, nadie sabe qué se rompe al cambiar un sistema.

#### Equipo informático
- Ordenadores, móviles, terminales, servidores, impresoras,... Persona o puesto al que está asignado. Fecha de compra. Garantía.

Son equipos que se renuevan con frecuencia (cada cuatro o cinco años). Es conveniente llevar un buen inventario.

#### Licencia de software
- Programa. Número de licencias. A quién están asignadas. Vencimiento. Coste.

Ver también [Cumplimiento jurídico](./juridico.md#licencia).

### Usuarios y seguridad

#### Usuario y Permisos
- Persona. Sistemas a los que accede. Perfil o rol en cada uno. Fechas de alta y de baja.

Las altas, bajas y cambios de puesto los comunica [Departamento de personal](./departamento_personal.md#empleado). Si no llegan a tiempo, quedan accesos abiertos de personas que ya no están.

#### Copia de seguridad
- Qué se copia. Frecuencia. Dónde se guarda. Última prueba de recuperación.

#### Incidente de seguridad
- Qué ha pasado. Sistemas y datos afectados. Medidas tomadas.

Si afecta a datos personales, es una [Brecha de seguridad](./juridico.md#brecha-de-seguridad) que puede ser necesario comunicar a otras instancias.

### Soporte

#### Incidencia o Petición de usuario
- Usuario. Sistema. Descripción. Prioridad. Técnico asignado. Tiempos de respuesta y de resolución.

#### Proyecto o Petición de desarrollo
- Quién lo pide. Qué se necesita. Prioridad. Estimación. Estado.

### Datos

#### Catálogo de productos de datos
- Qué significa cada dato. En qué sistema está. Qué departamento es responsable de mantenerlo.

IT no suele ser el dueño de los datos, sino de los sistemas que los contienen.

Entre otros muchos, los [Datos maestros](./datos_maestros.md) y sus responsables deberían aparecer aquí.

#### Almacén de datos
- Datos extraídos de todos los sistemas. Filtrados, adecuados y almacenados. Histórico.

IT se encarga de capturar, filtrar, adecuar y almacenar los datos en bruto y preelaborados. Para que los usuarios puedan consultarlos y analizarlos por sí mismos. Lo utilizan sobre todo [Dirección](./direccion.md#cuadro-de-mando-dashboard) y [Marketing](./marketing.md#estudio-de-comportamiento).

#### Calidad de los datos
- Duplicados. Datos incompletos. Datos que no coinciden entre sistemas. Responsable de corregirlos.

Lo ideal es que quien descubre un error lo corrija, o avise a quien mantiene ese dato.


## Algunos potenciales puntos de fricción

### Documentación de las integraciones

Quien programa una [Integración](./sistemas_de_informacion.md#integración) entre dos sistemas la deja funcionando y pasa al siguiente proyecto. Documentar qué datos pasan, de dónde a dónde y cuándo no le hace falta: él lo sabe. Pero lo necesitan:
- quien la tenga que modificar más adelante (a menudo otra persona, o un proveedor distinto),
- los departamentos usuarios, para saber de dónde vienen sus datos y a quién afecta un cambio en ellos,
- quien vigila la [Calidad de los datos](./sistemas_de_informacion.md#calidad-de-los-datos),
- etc.

Para facilitar el registro:
- Usar herramientas de integración que documenten automáticamente los flujos que gestionan.
- Que ninguna integración pase a producción sin una ficha mínima: sistemas de origen y destino, datos, frecuencia, responsable.

Para hacer ver su valor:
- Publicar el mapa de integraciones para toda la empresa. Es, en buena medida, el mapa de fuentes y consumidores de datos que se describe en este libro.

### Uso real de las aplicaciones y las licencias

IT conoce, por los registros de acceso, quién usa realmente cada aplicación y cada [Licencia de software](./sistemas_de_informacion.md#licencia-de-software). Para mantener los sistemas, ese dato le importa poco. Pero es muy útil para:
- [Administración general, Contabilidad y Finanzas](./administracion.md#centro-de-coste) (repartir el coste del software por centro de coste),
- [Compras](./compras.md#contrato-o-acuerdo-marco) (renegociar contratos de licencias que no se usan),
- [Cumplimiento jurídico](./juridico.md#licencia) (no usar más licencias de las contratadas),
- etc.

Para facilitar el registro:
- Obtenerlo automáticamente del inicio de sesión único (*single sign-on*) y de las consolas de administración de cada aplicación, en un informe periódico.

Para hacer ver su valor:
- Que cada departamento vea el coste del software que usa y las licencias asignadas que nadie utiliza; suele ser un ahorro inmediato.


## apéndice: algunos softwares habituales

| Sistema | Dominio | Muestra de algunos datos que maneja |
|---|---|---|
| ERP | Económico-administrativo | pedidos, órdenes, movimientos de stock, costes, facturación,... |
| CRM | Comercial | oportunidades, ofertas, motivos de pérdida,... |
| MES / MOM | Ejecución de producción | declaraciones de producción, paradas, scrap, tiempos,... |
| PLM / PDM | Ingeniería | BOMs, rutas de fabricación, revisiones, ECOs,... |
| WMS | Almacén | ubicaciones, movimientos, inventarios,... |
| GMAO / CMMS | Mantenimiento | órdenes, averías, preventivos, repuestos,... |
| SCADA / Historian | Procesos productivos | señales de sensor, estados de máquina,... |
| LIMS | Calidad | ensayos, resultados, certificados,... |
| EDI / portales cliente / extranets | Cadena de suministro | previsiones, comunicaciones, ASNs,... |
| etc.|||

Acrónimos:
- ERP (Enterprise Resource Planning)
- CRM (Customer Relationship Management)
- MES (Manufacturing Execution System)
- MOM (Manufacturing Operations Management)
- PLM (Product Lifecycle Management)
- PDM (Product Data Management)
- BOM (Bill Of Materials)
- ECO (Engineering Change Order)
- CMS (Content Management System)
- WMS (Warehouse Management System)
- WES (Warehouse Execution System)
- WCS (Warehouse Control System)
- GMAO (Gestión de Mantenimiento Asistido por Ordenador)
- CMMS (Computerized Maintenance Management System)
- SCADA (Supervisory Control and Data Acquisition)
- LIMS (Laboratory Information Management System)
- EDI (Electronic Data Interchange)
- ASN (Advanced Shipping Notice)
- etc.
