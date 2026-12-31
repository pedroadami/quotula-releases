<p align="center">
  <a href="README.md">English</a> &nbsp;&nbsp; <a href="README.pt-BR.md">Português</a> &nbsp;&nbsp; <strong>Español</strong>
</p>

<p align="center">
  <a href="https://pedroadami.com.br/quotula/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/quotula-logo-dark.svg">
      <img src="img/quotula-logo-light.svg" width="323" alt="Quotula">
    </picture>
  </a>
</p>

<p align="center">
  Quotula muestra en la barra de Windows o de Linux <strong>cuánta cuota de IA te queda</strong> y <strong>cuándo se renueva</strong>.
</p>

<p align="center">
  <img src="img/es-barra-borda.png" width="840" alt="Barra de Quotula en el borde de la pantalla con un anillo para cada servicio de IA">
</p>

## Cómo descargar Quotula

| Sistema | Dónde descargar la aplicación |
| --- | --- |
| **Windows 11 o Windows 10** (versión 2004 o posterior) | [Instala Quotula desde Microsoft Store](https://apps.microsoft.com/detail/9N5QX3CB9PH2) o [descarga el instalador x64](https://github.com/pedroadami/quotula-releases/releases/latest/download/Quotula-Setup-x64.exe) |
| **Ubuntu, Debian, Linux Mint o Zorin OS** | [Sigue las instrucciones de APT](https://apt.pedroadami.com.br) para actualizar Quotula junto con el sistema |
| **Arch Linux o CachyOS** | [Instala `quotula-bin` desde la carpeta `aur`](aur/) |
| **Extensión de GNOME u otras distribuciones de Linux** | [Elige el paquete en la página de versiones](https://github.com/pedroadami/quotula-releases/releases) |

Abre las **Preferencias** y selecciona **Conectar** para iniciar sesión en Claude Code, Codex o Antigravity. También puedes activar Grok, que viene desactivado.

Para instalar en Arch Linux o CachyOS, ejecuta:

```
git clone https://github.com/pedroadami/quotula-releases
cd quotula-releases/aur
makepkg -si
```

Después abre Quotula desde el menú o ejecuta `quotula`. Probado en CachyOS (Plasma 6, Wayland).

## Qué muestra Quotula

Elige si quieres ver **cuánto has usado** o **cuánto te queda** en cada cuenta. El panel calcula cuándo se agotará tu cuota al ritmo actual y te avisa si falta menos de una hora.

<p align="center">
  <img src="img/es-painel.png" width="360" alt="Panel con el consumo y la hora de renovación de la cuota de cada cuenta">
</p>

<p align="center">
  <img src="img/es-tema.png" width="840" alt="Opciones de apariencia de Quotula con el tema claro, oscuro o del sistema">
</p>

En Windows y en la aplicación para Linux, puedes elegir el tema claro, el oscuro o el del sistema.

## Cómo trata Quotula tus datos

Inicias sesión con la herramienta oficial de cada servicio. Quotula usa esa misma herramienta para consultar tu cuota. El historial de cuotas se guarda en tu equipo durante 90 días.

## Cómo verificar los paquetes

Compara el código SHA-256 del archivo ZIP que descargaste con el valor de `SHA256SUMS`. El archivo `SHA256SUMS.sig` contiene la firma ECDSA P-256 de esa lista.

La clave `Quotula APT` firma el repositorio APT. Su huella digital es `5660 8B79 5244 D8CB E265 F31A 81D8 4C0E 0399 C544`.

---

Este repositorio solo contiene los paquetes de cada versión. El código fuente es privado.

[Quotula](https://pedroadami.com.br/quotula/) es un proyecto independiente y no oficial, sin vínculos con Anthropic, OpenAI ni Google.
