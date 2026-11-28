# Arte de MiJuego (Blender)

Fuentes de arte del juego (repo de código: MiJuego). Los scripts que los procesan viven en `MiJuego/tools/blender/`
(ver su `README.md` y la skill `arte-blender`); aquí solo hay `.blend` y referencias. Cada equipo apunta a este repo con
la variable de entorno `ARTE_MIJUEGO` (por defecto `D:\proyectos\arteMijuegoBlender`).

**Regla de oro: se edita el fuente; lo generado (variantes, rig) no se guarda aquí** porque lo rehacen los scripts. Excepción: `perdiz_fuente.blend`, que se guarda para abrirlo sin regenerar.
Git lleva la historia: nada de copias `_v1`, `_v2`. Cerrar Blender antes de que un script sustituya un archivo.

| Carpeta | Archivo | Qué es |
|---|---|---|
| `fauna/jabali/` | `jabali_fuente.blend` | Fuente del jabalí (media malla con Mirror, `Basis`, `diamond`, `mag_*`, ejes a mano). Era `Jabalí_fuente_v8.blend`. |
| | `jabali_animaciones.blend` | Actions del jabalí sobre el rig (las que van al juego). Era `Jabalí_animaciones_v6.blend`. |
| `fauna/perdiz/` | `perdiz_boceto.blend` | Modelo a mano del usuario (2026-11-27, pose alerta). **Es el que se edita**: el fuente sale de él. |
| | `referencias/perdiz_alerta.jpg` | Foto de referencia del boceto. |
| | `perdiz_fuente.blend` | **Generado** desde el boceto con `MiJuego/tools/blender/partridge/rebuild.sh` (reparado, a escala, retocado, ala suelta con shape key `wing_open`). No se edita: se edita el boceto y se regenera. |

Nombres sin tildes ni espacios. Commits en castellano, en imperativo.
