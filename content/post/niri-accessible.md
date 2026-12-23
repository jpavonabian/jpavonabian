---
title: "niri-accessible: un escritorio accesible para NixOS (que no es para todo el mundo)"
date: 2026-12-23T10:53:48+01:00
draft: false
tags: ["NixOS","Niri","Orca","Linux","Lector de pantalla"]
categories: []
summary: "He publicado niri-accessible, una configuración de NixOS que convierte Niri en un escritorio usable con Orca y deja hablar a las consolas de texto con Espeakup."
description: "He publicado niri-accessible, una configuración de NixOS que convierte Niri en un escritorio usable con Orca y deja hablar a las consolas de texto con Espeakup."
---

He publicado [niri-accessible](https://github.com/jpavonabian/niri-accessible), una configuración de NixOS que convierte Niri en un escritorio usable con el lector de pantalla Orca y que lee las consolas de texto con Espeakup. Va con licencia GPL.

No es una distribución ni un instalador para cualquiera. Hay que saber lo que se hace, y eso, tristemente, deja fuera a mucha gente. Aun así, es una buena base de la que partir. De momento funciona en NixOS, pero no debería ser difícil adaptar el invento a otras distros.

En el foro de Audiogames me recomendaron i3 y [I38](https://git.stormux.org/storm/I38), el proyecto de Storm Dragon (Stormux) que hace accesible ese gestor de ventanas. Aprendí mucho de él. Pero i3 funciona sobre X11, que se está quedando atrás, y desde la versión 25.08 Niri, un gestor de ventanas para Wayland, habla con los lectores de pantalla. Así que me pasé a Niri, porque para qué usar Mate o Gnome si puedes sufrir y montarte el sistema a tu gusto.

## Niri no es un escritorio

Niri es solo un gestor de ventanas: coloca las ventanas, gestiona el teclado y las pantallas, y poco más. El terminal, el lanzador de aplicaciones, las notificaciones, el bloqueo de pantalla o el gestor de archivos los eliges tú.

Niri-accessible pone lo mínimo para que puedas encender el sistema y personalizarlo como te salga del pie.

## Qué trae

Son dos módulos de NixOS que se activan con una línea cada uno.

El del escritorio incluye:

- Orca, que arranca cuando activas Niri.
- Apaños para el sintetizador de voz y sus peleas con Pipewire.
- Un apaño para las notificaciones (se puede mejorar).
- Un apaño para el bloqueo de pantalla (se puede hacer más bonito y mejorar también).
- Un apaño para que el diálogo de contraseña de administrador se lea bien con Orca.
- Un panel de red para conectarse al Wi-Fi, adaptado del de I38.
- Un menú de apagado: apagar, reiniciar, suspender y cerrar sesión.
- Batería hablada. Un atajo dice la carga, y avisa al enchufar, al desenchufar y cuando queda poca.
- Volumen hablado. Al subirlo o bajarlo, dice cómo queda. También funciona con atajos, para teclados sin teclas de volumen.
- Un sonido al arrancar, para saber que la sesión está lista antes de que hable Orca.
- Una lista de atajos que se recorre con las flechas.
- Programas mínimos que Orca lee bien: mate-terminal, el gestor de archivos Caja, el editor Pluma y el lanzador xfce4-appfinder.

El otro módulo pone lector de pantalla en las consolas de texto (speakup) desde el arranque. Comparte la tarjeta de sonido con el escritorio, así que la consola sigue hablando aunque Niri esté en marcha. Puedes cambiar de TTY y tendrás voz.

## Para quién es, y para quién no

Esto no es para todo el mundo. Para usarlo necesitas:

- Tener NixOS instalado.
- Entender qué es un flake, o estar dispuesto a aprenderlo.
- Manejarte en la terminal y no asustarte con un error de compilación.
- Saber volver atrás cuando algo se rompe.

Si lo que buscas es encender un ordenador y que hable, sin tocar nada, esto no es lo tuyo. Para eso hay distribuciones pensadas desde el principio para personas ciegas, como Stormux. Me fastidia decirlo, porque la accesibilidad no debería exigir saber de sistemas. Pero hoy, en Linux, todavía lo exige.

Lo que sí es, es una base. Si sabes lo que haces, te ahorra semanas de pruebas. Y si alguien quiere construir algo más amable encima, ya tiene resueltas las partes que más cuestan.

## Lo que no hace

- No incluye aplicaciones como navegador, correo u ofimática. Cada cual pone las suyas.
- No toca las preferencias de Orca. La voz, la velocidad y los atajos son cosa de cada uno.
- No incluye sintetizadores privativos. Usa espeak-ng, y cada uno puede añadir el que quiera.

## Cómo probarlo

Con NixOS y los flakes activados, añade esto a tu `flake.nix`:

```nix
inputs.niri-accessible = {
  url = "github:jpavonabian/niri-accessible";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

Importa `niri-accessible.nixosModules.default` y activa las opciones:

```nix
niri-accessible.desktop = {
  enable = true;
  keyboardLayout = "es";
  speechLanguage = "es";
};
niri-accessible.consoleSpeech = {
  enable = true;
  voice = "es";
};
```

Después, `sudo nixos-rebuild switch --flake .`, entra en la consola y arranca Niri con `niri-session`. También se puede usar sin flakes. El README lo explica todo paso a paso, en inglés y en español.

Para personalizarlo no hace falta tocar el proyecto. Basta con un archivo de configuración propio de Niri que incluya el del proyecto y cambie solo lo que quieras. El README trae un ejemplo completo.

## Estado y agradecimientos

Lo sigo construyendo. La base está, y conforme me voy encontrando cositas las voy mejorando.

Nada de esto existiría sin otros:

- [I38](https://git.stormux.org/storm/I38), de Storm Dragon. El panel de red sale de su código, y el menú de apagado y la forma de manejar las notificaciones siguen su ejemplo.
- Los desarrolladores de Niri y de AccessKit, que llevaron los lectores de pantalla a Niri.
- Las personas de la lista de correo de Orca, cuyas respuestas de hace años siguen resolviendo dudas hoy.

Si lo pruebas, cuéntame qué tal. Los fallos y las ideas, en las [incidencias del repositorio](https://github.com/jpavonabian/niri-accessible/issues).