# Equipo de Dolor · Dashboard de seguimiento

Dashboard para el Equipo de Dolor de la Red de Salud UC CHRISTUS. Lee las planillas Excel del censo diario y genera indicadores, gráficos e informes.

**Abrir:** https://ignaciocooaravena-sys.github.io/dashboard-equipo-dolor/

## Qué hace

- Consolida uno o varios meses de censo y elimina duplicados por paciente (RUT y nombre).
- Episodios de PCA (EV, peridural, perineural), elastoméricas e IC por rangos de días, con mediana y RIC.
- Censo diario por sección (hospitalizados, seguimiento telefónico, SOS) e ingresos por día de la semana.
- Perfil de pacientes: grupo etario y categoría diagnóstica.
- Seguimiento telefónico: tasa de contacto y EVA extraída de las observaciones.
- Evolución mensual de indicadores y ficha por paciente.
- Revisión de calidad del registro (fechas inválidas, RUT con dígito verificador incorrecto, etc.).
- Exporta a Excel, informe PDF y gráficos PNG. Opción para anonimizar (iniciales, sin RUT).

## Privacidad

Los archivos se procesan solo en el navegador; no se envían a ningún servidor. Este repositorio no contiene datos de pacientes.

## Estructura esperada del Excel

Una hoja por día con nombre `DDMM`, fecha en la fila 3 y encabezados `CAMA · NOMBRE · EDAD · RUT · DIAGNÓSTICO · FECHA INST · PCA · FOLIO/FONO · OBSERVACIONES`. Las filas `LLAMADO` y `SOS` separan las secciones.

## Autor

Ignacio Coo Aravena — Enfermero, Red de Salud UC CHRISTUS
