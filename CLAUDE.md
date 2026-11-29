# AlmaWorker-Backend

Azure Function (Python 3.11) con los timers de Alma. Es un **disparador delgado**:
cada timer hace un `POST` a un endpoint `/internal/*` de `alma-backend` y nada más.
Toda la lógica de negocio vive en el backend.

## Reglas

- **No pongas lógica de negocio aquí.** Si un cambio necesita consultar la BD,
  llamar a Pharos, Graph, Genesys o SharePoint, va en `alma-backend` detrás de un
  endpoint `/internal/...`, y aquí solo se agrega o ajusta el timer que lo llama.
- Todo pasa por `_post_internal()` en `function_app.py`, que pone el header
  `X-Worker-Api-Key`. No armes otro cliente HTTP.
- Cada timer sigue el mismo patrón: `logging.info` al empezar, la llamada, log de
  la respuesta recortada (`resp.text[:2000]`), `raise_for_status()` y un
  `except` que hace `logging.exception`. Copia uno existente.
- **Horarios:** los CRON tienen 6 campos (con segundos) y corren en hora de Bogotá
  (`WEBSITE_TIME_ZONE`). Los timers están desfasados a propósito para no pisarse
  (buzón en el segundo 0, agenda en el 30, Monitor-IA en el minuto 2 de cada 5,
  bases del buzón en el minuto 17). Un timer nuevo debe buscar un hueco libre, y
  el comentario junto al `schedule` debe explicar el horario.
- Valores configurables por `os.getenv("NOMBRE", "default")`. Si agregas uno,
  documéntalo en el README y en `local.settings.json.example` (sin valores reales).
- El backend debe tener el endpoint `/internal/...` desplegado **antes** de que el
  timer llegue al mismo ambiente; si no, cada tick falla.
- **El código manda sobre el README:** el README tiene horarios desactualizados
  (por ejemplo, el Buzón Inteligente ya corre cada minuto con 4 en paralelo). Si
  cambias un timer, actualiza también la tabla del README.

## Ramas y despliegue

- `develop` → `skcoAlmaWorkerDev`; `main` → `skcoAlmaWorkerPrd`
  (`.github/workflows/azure-functionapp.yml`). No hay staging ni UAT.
- Cada push a esas ramas despliega. Trabaja en una rama `feat/...` o `chore/...`
  desde `develop` y abre PR.
- Commits en español, con el formato `tipo(alcance): descripción`, por ejemplo
  `feat(worker): timer de la Agenda de Asesorías (cada minuto)`.

## Local

```powershell
copy local.settings.json.example local.settings.json
func start
```

No hay pruebas automatizadas. Para verificar, revisa que `function_app.py`
importe sin errores (`python -c "import function_app"` con las dependencias
instaladas) y que el CRON sea válido.

## Qué puede hacer cada agente

- **Agente que lee (Explore):** puede leer todo el repo.
- **Agente `programador`:** edita `function_app.py`, README y el ejemplo de
  settings. No hace commit, push ni merge, no toca `.github/workflows` y nunca
  despliega ni cambia App Settings en Azure.
- **Sesión principal:** revisa el diff, decide el horario y coordina con el
  cambio del backend.
