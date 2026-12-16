# cosmic-settings-daemon en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Daemon que aplica ajustes al sistema: audio (cosmic-pipewire, audio-*), configuración y comunicación varlink/D-Bus.

## Relación con otros componentes
Es el backend de cosmic-settings y de otros componentes que necesitan estado/ajustes del sistema; sin GUI, sus cambios se notan en el sistema real.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/`, crates `audio-*`, `cosmic-pipewire`, `varlink-server` y `config/`.

Dificultad orientativa: ★★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-settings-daemon` · Upstream: `pop-os/cosmic-settings-daemon`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
