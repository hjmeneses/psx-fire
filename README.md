# PSX Fire

*English below.*

Fuente para OBS Studio con el fuego de la pantalla de título del DOOM de PlayStation, simulado en tiempo real con el algoritmo y la paleta de 37 colores originales, tal como los documentó Fabien Sanglard en [“How DOOM fire was done”](https://fabiensanglard.net/doom_fire_psx/).

<img src="images/psx-fire.gif" alt="El fuego de PSX Fire en movimiento sobre fondo negro" width="720">

- La simulación corre en la CPU, un byte por celda; la paleta, la transparencia y el escalado los aplica un shader en la GPU.
- Fondo transparente con fundido configurable, para ponerlo encima de la cámara o de cualquier escena.
- Viento, enfriamiento, pasos por segundo y tamaño de pixel.
- Encender y apagar con apagado gradual, reencender desde cero, y hotkeys para ambos.
- Opción **Orden clásico (PSX)** para recorrer la cuadrícula exactamente como el código original.
- No simula nada mientras la fuente no se ve.

**Estado:** versión 0.1.2, probada en OBS 33 en Windows y en Ubuntu 26.04 (WSL). El paquete de macOS sale del mismo código pero no se ha probado.

## Descarga e instalación

Descarga el último [release](https://github.com/hjmeneses/psx-fire/releases/latest) (compilado para OBS 33):

- **Windows:** con OBS cerrado, descomprime el `.zip` en `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./psx-fire-<versión>-x86_64-linux-gnu.deb`.
- **macOS:** instala el `.pkg`.

En una escena: **+ → Fuego PSX**.

## Compilar

Requiere CMake 3.28+ y Visual Studio 2022 con C++.

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

## macOS y Linux

El plugin se compila en CI para macOS y Ubuntu con cada cambio. Además, su efecto de GPU (`data/effects/psx-fire.effect`) se revisó sin abrir OBS con la misma traducción a GLSL que hace OBS en macOS y Linux, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D: compila en los dos. También se probó en OBS 33 real. El efecto carga sin errores en OpenGL y en Direct3D en Windows, y en OpenGL con Mesa en Ubuntu 26.04 (WSL). En ese Ubuntu el plugin se instaló con el `.deb` de la release, OBS lo cargó y en las capturas el fuego se anima. Falta probarlo en una Mac; si algo se ve distinto ahí, abre un issue.

En Linux, el `.deb` instala en `/usr`, donde busca plugins el OBS del PPA de Ubuntu (`ppa:obsproject/obs-studio`). El `.deb` de OBS que se publica en GitHub instala en `/usr/local` y no busca en `/usr`. Con ese OBS, enlaza `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/psx-fire.so` en `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` y `/usr/share/obs/obs-modules/plugins/psx-fire` en `/usr/local/share/obs/obs-modules/plugins/`.

> **Nota:** hasta la versión 0.1.1, el `.deb` usa la carpeta anterior de OBS: en esas rutas, cambia `obs-modules/plugins` por `obs-plugins`. Las versiones siguientes usan la carpeta nueva y piden OBS 33 o más nuevo.

## Transparencia y uso de IA

Siguiendo las [directrices de recursos de OBS](https://obsproject.com/forum/resources/) y la [política de IA de OBS Studio](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **Asistencia de IA:** Este plugin se desarrolló con apoyo de asistentes de programación de IA para la implementación en C (simulación de fuego y shader GPU), el CI multiplataforma y la documentación, bajo dirección, revisión y pruebas del autor.
- **Verificación y pruebas:** Compilado en CI para Windows, macOS y Ubuntu, y probado en vivo en OBS Studio 33 en Windows y en Ubuntu 26.04 (WSL) (el paquete de macOS sale del mismo código sin pruebas en hardware).

---

## English

An OBS Studio source with the fire from the title screen of the PlayStation port of DOOM, simulated in real time with the original algorithm and 37-colour palette, as documented by Fabien Sanglard in [“How DOOM fire was done”](https://fabiensanglard.net/doom_fire_psx/).

<img src="images/psx-fire.gif" alt="The PSX Fire flames moving over a black background" width="720">

- The simulation runs on the CPU, one byte per cell; the palette, transparency and scaling are applied by a shader on the GPU.
- Transparent background with an adjustable fade, so it can sit over the camera or any scene.
- Wind, cooling, steps per second and pixel size.
- Turn on and off with a gradual die-down, reignite from scratch, and hotkeys for both.
- **Classic order (PSX)** option to walk the grid exactly like the original code.
- It simulates nothing while the source is not visible.

**Status:** version 0.1.2, tested in OBS 33 on Windows and on Ubuntu 26.04 (WSL). The macOS package is built from the same code but untested.

### Download and install

Download the latest [release](https://github.com/hjmeneses/psx-fire/releases/latest) (built for OBS 33):

- **Windows:** with OBS closed, unzip the `.zip` into `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./psx-fire-<version>-x86_64-linux-gnu.deb`.
- **macOS:** install the `.pkg`.

In a scene: **+ → PSX Fire**.

### Build

Requires CMake 3.28+ and Visual Studio 2022 with C++.

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

### macOS and Linux

The plugin is built in CI for macOS and Ubuntu on every change. Its GPU effect (`data/effects/psx-fire.effect`) was also checked without opening OBS, using the same GLSL translation OBS performs on macOS and Linux and compiling the result with glslang (the OpenGL reference compiler), as well as with the Direct3D compiler: it compiles on both. It was also tried in real OBS 33. The effect loads without errors on OpenGL and Direct3D on Windows, and on OpenGL with Mesa on Ubuntu 26.04 (WSL). On that Ubuntu the plugin was installed from the release `.deb`, OBS loaded it, and in the captures the fire animates. It still needs a try on a Mac; if something looks different there, please open an issue.

On Linux, the `.deb` installs to `/usr`, where the OBS from the Ubuntu PPA (`ppa:obsproject/obs-studio`) looks for plugins. The OBS `.deb` published on GitHub installs to `/usr/local` and does not look in `/usr`. With that OBS, link `/usr/lib/x86_64-linux-gnu/obs-modules/plugins/psx-fire.so` into `/usr/local/lib/x86_64-linux-gnu/obs-modules/plugins/` and `/usr/share/obs/obs-modules/plugins/psx-fire` into `/usr/local/share/obs/obs-modules/plugins/`.

> **Note:** up to version 0.1.1, the `.deb` uses the previous OBS folder: in those paths, replace `obs-modules/plugins` with `obs-plugins`. Later versions use the new folder and require OBS 33 or newer.

### Development Transparency & AI Disclosure

In compliance with the [OBS Project Resource Guidelines](https://obsproject.com/forum/resources/) and the [OBS AI/Machine Learning Policy](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **AI Assistance:** This plugin was developed with the assistance of AI coding tools for C implementation (fire simulation and GPU shader), cross-platform CI, and documentation, under the author's direction, review, and testing.
- **Verification & Testing:** Built in CI for Windows, macOS, and Ubuntu, and tested live in OBS Studio 33 on Windows and on Ubuntu 26.04 (WSL) (the macOS package is built from the same code and untested on hardware).

## License

GPL-2.0-or-later, like OBS Studio. See [LICENSE](LICENSE).
