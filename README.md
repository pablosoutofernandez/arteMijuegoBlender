# Arte de MiJuego (Blender)

Fuentes de arte del juego (repo de código: MiJuego). Los scripts que los procesan viven en `MiJuego/tools/blender/`
(ver su `README.md` y la skill `arte-blender`); aquí solo hay `.blend` y referencias. Cada equipo apunta a este repo con
la variable de entorno `ARTE_MIJUEGO` (por defecto `D:\proyectos\arteMijuegoBlender`).

**Regla de oro: se edita el fuente; lo generado (variantes, rig) no se guarda aquí** porque lo rehacen los scripts. Excepción: `perdiz_rig.blend`, para abrirlo desde cualquier equipo.
Git lleva la historia: nada de copias `_v1`, `_v2`. Cerrar Blender antes de que un script sustituya un archivo.

| Carpeta | Archivo | Qué es |
|---|---|---|
| `fauna/jabali/` | `jabali_fuente.blend` | Fuente del jabalí (media malla con Mirror, `Basis`, `diamond`, `mag_*`, ejes a mano). Era `Jabalí_fuente_v8.blend`. |
| | `jabali_animaciones.blend` | Actions del jabalí sobre el rig, hechas para el cuerpo anterior. Era `Jabalí_animaciones_v6.blend`. Se edita aquí si se retocan los clips; después se vuelven a adaptar con `retarget_legs.py`. |
| | `jabali_animaciones_reorientadas.blend` | **Generado** (2026-12-10, `MiJuego/tools/blender/boar/retarget_legs.py`): los clips de arriba adaptados al cuerpo nuevo. **Son los que van al juego** (`rebuild.sh` y `update_anims.sh` los usan si están). |
| `fauna/perdiz/` | `perdiz_fuente.blend` | Fuente de la perdiz (media malla con Mirror). **Es el que se edita** (usuario, 2026-11-28); los ejes, el `diamond`, los `mag_*` y las variantes los genera `MiJuego/tools/blender/partridge/rebuild.sh` en `out/perdiz/`. |
| | `perdiz_rig.blend` | **Generado** (variantes + rig de 23 huesos con IK en las patas; `MiJuego/tools/blender/partridge/rebuild.sh`). Se guarda aquí para abrirlo (usuario, 2026-11-29); no se edita: se rehace desde el fuente. |
| | `perdiz_boceto.blend` | Boceto a mano del usuario (2026-11-27, pose alerta) del que salió el fuente: historia, ya no se edita. |
| | `referencias/perdiz_alerta.jpg` | Foto de referencia del boceto. |
| `fauna/conejo/` | `conejo_fuente.blend` | Fuente del conejo (media malla con Mirror, `Basis`, `diamond`, 17 ejes libres, `mag_*`, grupos de vértices de las piezas y la gorguera aparte). **Es el que se edita**; las variantes las genera `MiJuego/tools/blender/rabbit/rebuild.sh` en `out/conejo/`. |
| | `conejo_boceto.blend` | Modelo a mano del usuario (2026-12-03, agazapado) del que salió el fuente: es el punto 0,7 del camino Basis → diamond. Historia, ya no se edita. |
| `fauna/corzo/` | `corzo_fuente.blend` | Fuente del corzo (2026-12-21; media malla con Mirror, `Basis` = pequeño, `diamond` = grande, 24 ejes libres, 4 `mag_*` y anclajes de ojos y cuerna; cara retocada por el usuario el 2026-12-22). **Es el que se edita**; los ejes los hace `MiJuego/tools/blender/roe_deer/add_axes.py`. |
| | `corcino_fuente.blend` | La cría: malla propia deformada desde el corzo (por script, manos bajo el pecho; sin ejes todavía). |
| | `corcino_rig.blend` | Generado (2026-12-22): el corcino con rig e IK de patas, de `MiJuego/tools/blender/roe_deer/rebuild_fawn.sh` (no se edita; con el retoque de manos propuesto, +4 cm, que el fuente aún no lleva). |
| | `corzo_boceto.blend` | Modelo a mano del usuario (2026-12-21) tal como lo entregó: el adulto medio. Historia, ya no se edita. |
| `personaje/` | `chico_fuente.blend` | Malla del chico adolescente (2026-12-07; brief en `MiJuego/docs/arte/personaje.md`), una de las dos mallas base (chico y chica, usuario 2026-12-08). Malla de TRELLIS desde la imagen del usuario, con las costuras unidas (una pieza cerrada, ~8 100 triángulos), escalada a 1,70 m con la gorra, mirando a -Y y con la textura empaquetada. Sin ejes. |
| | `chico_ejes.blend` | El chico con los ejes (`complexion`, `edad_adulto`, `mochila_llena`; primeras versiones por script del 2026-12-07) y las zonas (`zona_*`). **Es el que se edita** para los ejes; lo lee `build_hunter.py --axes`. Mismos vértices, en el mismo orden, que `mixamo/chico_rig.fbx`. |
| | `referencias/chico_hoja.png`, `chico_frente.png` | Hoja de personaje (frente, lado y espalda) y vista de frente de la que salió el modelo. |
| | `referencias/chico_trellis.glb` | Lo que dio TRELLIS, sin tocar. |
| | `mixamo/chico_rig.fbx`, `mixamo/clips/*.fbx` | El chico con el esqueleto de Mixamo (sin dedos) y los clips elegidos, cada uno con el nombre que usa el juego (walk, hold_rifle...); valen también para la chica. Los lee `MiJuego/tools/blender/personaje/build_hunter.py` (rama `exp/personaje`). No se editan: si cambia la malla, se vuelve a subir a Mixamo. |
| | `chica_fuente.blend` | La chica (2026-12-07), la otra malla base (usuario, 2026-12-08: dos mallas con los mismos huesos y clips, ejes sutiles con los mismos nombres). Misma preparación que el chico (TRELLIS, una pieza, 1,70 m, mira a -Y; una arista con tres caras sin arreglar). |
| | `chica_ejes.blend` | La chica con los ejes (`complexion`, `edad_adulto`, `mochila_llena`) y las zonas `zona_mochila` y `zona_pelo`: primeras versiones de `MiJuego/tools/blender/personaje/make_axes.py` (2026-12-09, con las reglas medidas en los del chico). **Es el que se edita** para los ejes; lo lee `build_hunter.py --axes`. Mismos vértices, en el mismo orden, que `mixamo/chica_rig.fbx`. |
| | `mixamo/chica_rig.fbx` | La chica con el esqueleto de Mixamo (sin dedos), en pose T. La lee `build_hunter.py --rig`. No se edita. |
| | `mixamo/chica_para_mixamo.fbx` | La chica exportada de `chica_fuente.blend` para subirla al auto-rig de Mixamo (se genera; lo que vuelve es `mixamo/chica_rig.fbx`). |
| `armas/` | `rifle_tripo.glb`, `escopeta_tripo.glb` | Lo que dio Tripo (2026-12-08), sin tocar: rifle de cerrojo con visor y escopeta (salió superpuesta y corta). |
| | `rifle_fuente.blend`, `escopeta_fuente.blend` | Las armas preparadas por `MiJuego/tools/blender/armas/prepare_weapon.py` (orientadas, x1,15 sobre lo real, empuñadura en el origen; la escopeta con los cañones alargados y yuxtapuestos). **Son las que se editan**: los anclajes `socket_grip` (mano derecha) y `socket_forend` (mano izquierda) se pueden mover. Enteras: se partirán en piezas para las variantes. |
| | `referencias/chica_hoja.png`, `chica_frente.png`, `chica_trellis.glb` | Su hoja (frente y espalda), la vista de frente recortada (mano derecha rehecha en espejo) y lo que dio TRELLIS. |
| `flora/encina/` | `encina.blend` | **Generado** por `MiJuego/tools/blender/flora/rebuild.sh --regenerar` (2026-12-06): 8 encinas de dehesa y 8 chaparros, dos LOD cada una, con sus datos (extras `flora`). Se guarda aquí para abrirlo; un retoque a mano se conserva si se exporta sin `--regenerar`. |
| `flora/jara/` | `jara.blend` | Igual: 8 jaras pringosas. |
| `flora/pino/`, `flora/fresno/`, `flora/retama/`, `flora/zarza/` | `<especie>.blend` | Igual (2026-12-11): 8 pinos piñoneros, 8 fresnos, 8 retamas y 8 zarzas. |

Nombres sin tildes ni espacios. Commits en castellano, en imperativo.
