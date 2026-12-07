# Arte de MiJuego (Blender)

Fuentes de arte del juego (repo de código: MiJuego). Los scripts que los procesan viven en `MiJuego/tools/blender/`
(ver su `README.md` y la skill `arte-blender`); aquí solo hay `.blend` y referencias. Cada equipo apunta a este repo con
la variable de entorno `ARTE_MIJUEGO` (por defecto `D:\proyectos\arteMijuegoBlender`).

**Regla de oro: se edita el fuente; lo generado (variantes, rig) no se guarda aquí** porque lo rehacen los scripts. Excepción: `perdiz_rig.blend`, para abrirlo desde cualquier equipo.
Git lleva la historia: nada de copias `_v1`, `_v2`. Cerrar Blender antes de que un script sustituya un archivo.

| Carpeta | Archivo | Qué es |
|---|---|---|
| `fauna/jabali/` | `jabali_fuente.blend` | Fuente del jabalí (media malla con Mirror, `Basis`, `diamond`, `mag_*`, ejes a mano). Era `Jabalí_fuente_v8.blend`. |
| | `jabali_animaciones.blend` | Actions del jabalí sobre el rig (las que van al juego). Era `Jabalí_animaciones_v6.blend`. |
| `fauna/perdiz/` | `perdiz_fuente.blend` | Fuente de la perdiz (media malla con Mirror). **Es el que se edita** (usuario, 2026-11-28); los ejes, el `diamond`, los `mag_*` y las variantes los genera `MiJuego/tools/blender/partridge/rebuild.sh` en `out/perdiz/`. |
| | `perdiz_rig.blend` | **Generado** (variantes + rig de 23 huesos con IK en las patas; `MiJuego/tools/blender/partridge/rebuild.sh`). Se guarda aquí para abrirlo (usuario, 2026-11-29); no se edita: se rehace desde el fuente. |
| | `perdiz_boceto.blend` | Boceto a mano del usuario (2026-11-27, pose alerta) del que salió el fuente: historia, ya no se edita. |
| | `referencias/perdiz_alerta.jpg` | Foto de referencia del boceto. |
| `fauna/conejo/` | `conejo_fuente.blend` | Fuente del conejo (media malla con Mirror, `Basis`, `diamond`, 17 ejes libres, `mag_*`, grupos de vértices de las piezas y la gorguera aparte). **Es el que se edita**; las variantes las genera `MiJuego/tools/blender/rabbit/rebuild.sh` en `out/conejo/`. |
| | `conejo_boceto.blend` | Modelo a mano del usuario (2026-12-03, agazapado) del que salió el fuente: es el punto 0,7 del camino Basis → diamond. Historia, ya no se edita. |
| `personaje/` | `chico_fuente.blend` | Fuente del personaje (2026-12-07; brief en `MiJuego/docs/arte/personaje.md`): el chico adolescente, base de todos los personajes (los ejes de sexo, edad, complexión y cara irán encima). Malla de TRELLIS desde la imagen del usuario, con las costuras unidas (una pieza cerrada, ~8 100 triángulos), escalada a 1,70 m con la gorra, mirando a -Y y con la textura empaquetada. **Es el que se edita.** |
| | `referencias/chico_hoja.png`, `chico_frente.png` | Hoja de personaje (frente, lado y espalda) y vista de frente de la que salió el modelo. |
| | `referencias/chico_trellis.glb` | Lo que dio TRELLIS, sin tocar. |
| | `mixamo/chico_rig.fbx`, `mixamo/clips/*.fbx` | El chico con el esqueleto de Mixamo (sin dedos) y los clips elegidos, cada uno con el nombre que usa el juego (walk, crouch_idle...). Los lee `MiJuego/tools/blender/personaje/build_hunter.py` (rama `exp/personaje`). No se editan: si cambia la malla, se vuelve a subir a Mixamo. |
| | `chica_fuente.blend` | La chica (2026-12-07): referencia para el eje de sexo y fuente de la coleta como pieza; no es una malla del juego (la base es el chico). Misma preparación que el chico (TRELLIS, una pieza, 1,70 m, mira a -Y; una arista con tres caras sin arreglar). |
| | `referencias/chica_hoja.png`, `chica_frente.png`, `chica_trellis.glb` | Su hoja (frente y espalda), la vista de frente recortada (mano derecha rehecha en espejo) y lo que dio TRELLIS. |
| `flora/encina/` | `encina.blend` | **Generado** por `MiJuego/tools/blender/flora/rebuild.sh --regenerar` (2026-12-06): 8 encinas de dehesa y 8 chaparros, dos LOD cada una, con sus datos (extras `flora`). Se guarda aquí para abrirlo; un retoque a mano se conserva si se exporta sin `--regenerar`. |
| `flora/jara/` | `jara.blend` | Igual: 8 jaras pringosas. |

Nombres sin tildes ni espacios. Commits en castellano, en imperativo.
