# Kuro Launcher

Launcher nativo de Minecraft para Windows construido con **Avalonia UI 11** y **.NET 8** (sin WebView2 ni Electron).

## Características

- **Instancias:** creación manual (Vanilla, Forge, NeoForge, Fabric, Quilt), importación de carpetas (con autodetección de versión, loader e icono) e importación directa de `.zip` y `.rar`.
- **Vistas múltiples:** Tarjetas, Compacta y Lista.
- **Administrador de mods:** activar/desactivar mods (`.jar` ↔ `.jar.disabled`), eliminar, arrastrar y soltar `.jar`, y restauración de modpacks sincronizados con CurseForge.
- **CurseForge integrado:** búsqueda de modpacks, descarga de cliente, descarga de Server Pack oficial y actualización de modpacks.
- **Cuentas:** inicio de sesión oficial con Microsoft (Device Code) y modo Offline.
- **Motor de lanzamiento:** descarga automática de Java (Adoptium Temurin 8/17/21), RAM global o por instancia, resolución/pantalla completa, consola en vivo y cierre forzado.
- **Personalización:** fondo de pantalla con brillo y desenfoque GPU, diseño Obsidian Noir + Violeta Pastel.
- **Auto-actualización:** actualización directa desde GitHub Releases conservando ajustes, instancias y cuenta.

## Instalación

Descarga `KuroLauncher-Setup.exe` (instalador) o `KuroLauncher.exe` (portable) desde la sección [Releases](https://github.com/KurosagiStar/Kuro-Launcher/releases).

## Compilar desde el código fuente

Requiere **.NET 8 SDK** (y opcionalmente **Inno Setup 6** para generar el instalador):

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o release
```

Para habilitar CurseForge en compilaciones propias, crea un archivo `.env` en la raíz:

```env
CURSEFORGE_API_KEY='tu_api_key_de_curseforge'
```
