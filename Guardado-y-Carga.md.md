# Guardado y Carga

Formato mínimo de archivo `save.txt`:
- **Línea 1**: 9 caracteres del tablero (`X`, `O`, `.` para vacío).
- **Línea 2**: turno actual (`X` u `O`).

### API mínima
```cpp
// SaveManager.h
bool SaveGame(const char board[3][3], char turn, const std::string& path="save.txt");
bool LoadGame(char board[3][3], char& turn, const std::string& path="save.txt");