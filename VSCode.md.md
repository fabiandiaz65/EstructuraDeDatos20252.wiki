# Compilación en VSCode

Coloca esto en `.vscode/tasks.json` (compila todos los .cpp):
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Compilar (todos los .cpp)",
      "type": "shell",
      "command": "g++",
      "args": [
        "-g", "-std=c++17", "-Wall",
        "main.cpp", "tablero.cpp", "jugador.cpp", "SaveManager.cpp", "juego.cpp",
        "-o", "triqui.exe"
      ],
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"]
    }
  ]
}


Depurar con F5 → .vscode/launch.json:


{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Depurar triqui",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/triqui.exe",
      "args": [],
      "cwd": "${workspaceFolder}",
      "externalConsole": true,
      "MIMode": "gdb",
      "miDebuggerPath": "C:/mingw64/bin/gdb.exe",
      "environment": [{ "name": "PATH", "value": "C:\\\\mingw64\\\\bin;${env:PATH}" }],
      "preLaunchTask": "Compilar (todos los .cpp)"
    }
  ]
}


```markdown
# Estructura del código

- `main.cpp`: punto de entrada; orquesta el menú principal y el ciclo del juego.
- `juego.cpp/.h`: lógica de partidas, control de turnos.
- `tablero.cpp/.h`: representación del tablero 3x3, validaciones y estado.
- `jugador.cpp/.h`: operaciones relacionadas con los jugadores.
- `SaveManager.cpp/.h`: persistencia de estado a archivo de texto simple.

Lenguaje: **C++17**.