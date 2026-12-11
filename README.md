# Retenciones

Reporte de retenciones en RAP / ABAP Cloud (S/4HANA Cloud Private).

`Retenciones.docx` tiene el contexto original. El código fuente actualizado está en `src/`:

| Archivo | Objeto |
|---|---|
| `src/zi_fiap_rep_ret.ddls.asddls` | Custom Entity `ZI_FIAP_REP_RET` |
| `src/zcl_fiap_retenciones_dpc.clas.abap` | Query provider `ZCL_FIAP_RETENCIONES_DPC` |
| `src/zcl_fiap_ret_log.clas.abap` | Clase de lógica `ZCL_FIAP_RET_LOG` |

## Ajustes

- Nueva columna **CAI**: el `CONSEC` se obtiene de `ZI_COM_PFA_BASE` (sociedad, `BELNR` = documento MIRO obtenido de `I_JournalEntry`-`OriginalReferenceDocument` cuando `ReferenceDocumentType` = `RMRP`, `MIROGJAHR`) o, si no está ahí, de `ZI_RE_PFA_H` (`CompanyCode`, `DocumentNumber`, `DocumentYear` → `Consec`); el CAI se lee de `ZPFA_FACT_CAI` (CONSEC de `ZI_COM_PFA_BASE`) o de `ZI_RE_COM_PFA_CAI` (UUID de `ZI_RE_PFA_H`). Si sigue sin CAI, se busca en `ZPFA_CAI` por acreedor, organización de compras y Núm. Doc. Factura (texto de cabecera) dentro del rango `FACTL`–`FACTH`.
- El filtro **Documento Contable** ahora se aplica (antes la DPC no lo leía).
- `enriquecer_datos_z`: la lectura de `ZPFA_DATA` usa sociedad + documento + ejercicio (antes solo sociedad).
- Llave de la entidad ampliada con `AccountingDocumentItem` y `WithholdingTaxType` para evitar filas con llave repetida en Fiori.
- La DPC procesa el ordenamiento de columnas (`get_sort_elements`) y la búsqueda libre (`get_search_expression`).
- Detalle (Object Page): la lectura por llave funciona sin el filtro País, y la entidad define encabezado y secciones Documento / Proveedor / Retención.
- Montos (Total Factura, Sujeto y Retenido ML/ME) solo con importe; cada uno tiene su columna de moneda (documento para factura y ME, sociedad para ML).
- Datos del proveedor: `I_Supplier` se lee `WITH PRIVILEGED ACCESS` (no depende del rol del usuario).
- Núm. Doc. Factura se toma del texto de cabecera del documento contable (`AccountingDocumentHeaderText`).
- Filtros: la DPC aplica sobre el resultado cualquier filtro de "Adaptar filtros" (p. ej. Fecha Compensación).
- Núm. Doc. Factura con formato `000-000-00-00000000` solo en las líneas que tienen CAI (si el número tiene 16 dígitos).
