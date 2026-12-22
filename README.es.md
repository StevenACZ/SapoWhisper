<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Icono de SapoWhisper">
</p>
<h1 align="center">SapoWhisper</h1>
<p align="center">Habla y el texto aparece donde estabas escribiendo.</p>
<p align="center"><a href="README.md">English</a> &nbsp; <strong>Español</strong></p>
<p align="center">
  <a href="https://github.com/StevenACZ/SapoWhisper/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/SapoWhisper?label=versi%C3%B3n&color=2563eb" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 o posterior">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-16a34a" alt="Licencia MIT"></a>
  <a href="https://github.com/StevenACZ/SapoWhisper"><img src="https://img.shields.io/github/stars/StevenACZ/SapoWhisper?label=estrellas&color=f59e0b" alt="Estrellas en GitHub"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/SapoWhisper/releases/latest"><img src="https://img.shields.io/badge/Descargar_para_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar para Mac"></a>
  <a href="https://sapo.stevenacz.com/es/"><img src="https://img.shields.io/badge/Sitio_web-4b5563?style=for-the-badge" alt="Sitio web"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Dictado de una frase con SapoWhisper y el texto que aparece en una nota">
</p>

## Funciones

- **Un solo atajo:** presiona Option + Espacio, habla y vuelve a presionarlo. El texto se pega en la app que estabas usando. Puedes cambiar el atajo.
- **Sin internet o en la nube:** Whisper en tu propia Mac, tu propio servidor NVIDIA, Deepgram o ElevenLabs.
- **Dictado en tiempo real:** el audio se guarda mientras hablas, y un motor de respaldo opcional puede procesar la grabación completa.
- **Historial con búsqueda:** escucha cualquier grabación o transcríbela de nuevo con otro motor.
- **No se pierde nada:** pausa, reanuda o cancela una grabación, y recupera las interrumpidas al volver a abrir la app.
- **Tu vocabulario:** agrega nombres y términos técnicos para que se escriban bien. Empieza vacío y se conserva entre versiones.
- **Limpieza con IA opcional:** ordena o traduce el texto con un proveedor compatible con OpenAI.
- **Interfaz en inglés y español.**

### Motores de transcripción

| Motor | Dónde corre | Ideal para |
| --- | --- | --- |
| Whisper MLX | Tu Mac | Dictar sin internet, después de descargar un modelo |
| Servidor de IA local | Tu red | Usar un servidor NVIDIA propio |
| Deepgram Nova-3 | Nube | Grabaciones terminadas con buena precisión |
| Deepgram Flux | Nube, en tiempo real | Dictado en vivo rápido |
| ElevenLabs Scribe | Nube, terminadas o en tiempo real | Transcribir con Scribe |

## Instalación

Necesitas una Mac con Apple Silicon (M1 o posterior) y macOS 14 o posterior.

**Descarga:** baja el DMG de la [última versión](https://github.com/StevenACZ/SapoWhisper/releases/latest), ábrelo y arrastra SapoWhisper a Aplicaciones. Está firmado y notarizado.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask sapowhisper
```

SapoWhisper busca versiones nuevas en GitHub cada 30 minutos y cuando tu Mac despierta. Las instalas con un clic y puedes apagar la búsqueda en Configuración.

## Permisos

- **Micrófono:** para grabar tu voz.
- **Accesibilidad:** para pegar el texto por ti.
- **Monitoreo de entrada:** solo si eliges un atajo de doble modificador.
- **Red local:** solo si usas tu propio servidor.

## Privacidad

Las grabaciones y los textos se quedan en el historial local, con el tiempo de retención que elijas. Whisper MLX procesa el audio en tu Mac. Un motor en la nube o tu propio servidor recibe el audio y las pistas de reconocimiento que necesita, y la limpieza con IA opcional envía el texto al proveedor que elijas. Las claves de API viven en el Llavero de macOS. Más detalle en [SECURITY.md](SECURITY.md) (en inglés).

## Compilar desde el código

Necesitas Xcode, su Metal Toolchain y `gitleaks`.

```sh
git clone https://github.com/StevenACZ/SapoWhisper.git
cd SapoWhisper
make tools
make ci-check
```

Después abre `SapoWhisper.xcodeproj` y ejecuta el esquema `SapoWhisper`.

## Más información

- [Arquitectura](ARCHITECTURE.md) (en inglés)
- [Cómo se miden los motores](BENCHMARKS.md) (en inglés)
- [Cambios](CHANGELOG.md), [contribuir](CONTRIBUTING.md) y [seguridad](SECURITY.md) (en inglés)

## Licencia

[MIT](LICENSE)
