# 🏛️ Datasets Municipales - Gestión de Trámites TUPA y Selección CAS

![Estado](https://img.shields.io/badge/Estado-Activo-10b981?style=flat-square)
![Registros](https://img.shields.io/badge/Registros-3%2C000_Filas-0ea5e9?style=flat-square)
![Formato](https://img.shields.io/badge/Formato-CSV_(UTF--8)-8b5cf6?style=flat-square)
![Uso](https://img.shields.io/badge/TensorFlow-Google_Colab_%26_TF.js-f59e0b?style=flat-square)

Este repositorio almacena los dos conjuntos de datos utilizados para entrenar las redes neuronales.

El objetivo de estos datos es resolver dos problemas cotidianos en la gestión municipal mediante **Machine Learning**: <br>
priorizar los trámites documentarios para evitar retrasos en ventanilla y agilizar la revisión de currículos en las convocatorias de personal CAS sin errores manuales.

---

## 📂 Archivos del Repositorio

### 1. `muniyau_tramites_gobpe.csv` (Clasificación Multiclase)
Contiene **1,500 registros** basados en el flujo de atención de Mesa de Partes según el **TUPA Municipal** y los plazos de la **Ley N° 27444** (límite legal de 30 días hábiles).

| Columna | Tipo | Descripción sencilla |
| :--- | :---: | :--- |
| `nivel_impacto_tupa` | Entrada (`1 - 10`) | Qué tan delicado o urgente es el trámite según el TUPA (ej. `2` = copia simple, `9` = inspección de Defensa Civil). |
| `dias_habiles_espera` | Entrada (`1 - 30`) | Días hábiles que el expediente lleva esperando respuesta en la municipalidad. |
| `ciudadanos_afectados` | Entrada (`1 - 100`) | Cantidad de vecinos involucrados (`1` = trámite individual, `>20` = reclamo vecinal o comunitario). |
| `requisitos_validados_pct` | Entrada (`0 - 100%`) | Porcentaje de documentos y requisitos que están completos y sin observaciones. |
| **`prioridad_clase`** | **Salida (`0, 1, 2`)** | **`0`**: Regular (En plazo) · **`1`**: Urgente (Prioridad alta) · **`2`**: Crítico (Alerta inmediata). |

---

### 2. `muniyau_curriculos_cas.csv` (Clasificación Binaria)
Contiene **1,500 perfiles** estructurados según los criterios de evaluación curricular de las convocatorias **CAS (D.L. N° 1057 - SERVIR)**.

| Columna | Tipo | Descripción sencilla |
| :--- | :---: | :--- |
| `experiencia_general_anios` | Entrada (`0 - 20`) | Años totales de experiencia laboral general acreditada por el postulante. |
| `experiencia_sector_publico` | Entrada (`0 - 12`) | Años de experiencia trabajando específicamente en municipalidades o entidades del Estado. |
| `grado_academico_nivel` | Entrada (`1 - 4`) | Nivel de estudios: `1` = Técnico, `2` = Bachiller, `3` = Titulado/Colegiado, `4` = Maestría. |
| `puntaje_requisitos_cas` | Entrada (`20 - 100`) | Puntaje obtenido en cursos de gestión pública y manejo de sistemas estatales (SIAF, SIGA, SEACE). |
| **`resultado_apto`** | **Salida (`0, 1`)** | **`0`**: No Apto / Observado (No cumple el perfil mínimo) · **`1`**: Apto (Pasa a etapa de entrevista). |
