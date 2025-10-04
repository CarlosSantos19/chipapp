# 🔐 Lector de Códigos NFC/RFID

Aplicación web para capturar códigos desde chips NFC, RFID o entrada manual.

## 🚀 Características

- 📱 **Lectura NFC directa** - Usa Web NFC API en dispositivos Android compatibles
- 🔌 **Conexión WebSocket** - Conecta lectores externos vía WebSocket
- ⌨️ **Entrada manual** - Ingresa códigos manualmente
- 📊 **Estadísticas en tiempo real** - Códigos totales, únicos y tiempo de sesión
- 💾 **Exportación** - Descarga todos los códigos capturados en archivo de texto
- 🎨 **Interfaz moderna** - Diseño responsive con gradientes púrpura

## 📋 Requisitos

### Para lectura NFC directa:
- Chrome o Edge en **Android**
- HTTPS o localhost

### Para WebSocket:
- Cualquier navegador moderno
- Servidor WebSocket con lector NFC/RFID

### Para entrada manual:
- Cualquier navegador moderno

## 🔧 Uso

### Método 1: Abrir directamente
```bash
# Windows
start chip.html

# macOS/Linux
open chip.html
```

### Método 2: Servidor local
```bash
python -m http.server 8000
# Visita http://localhost:8000/chip.html
```

## 🔌 Integración WebSocket

La aplicación se conecta por defecto a `ws://localhost:8080`.

El servidor debe enviar códigos como mensajes de texto plano:
```python
# Ejemplo con Python
import asyncio
import websockets

async def enviar_codigo(websocket):
    await websocket.send("ABC123")
```

## 📦 Estructura

- `chip.html` - Aplicación completa (HTML + CSS + JavaScript)
- `CLAUDE.md` - Guía para desarrollo con Claude Code

## 🎯 Funcionalidades

- ✅ Captura de códigos NFC/RFID
- ✅ Almacenamiento con timestamp y origen
- ✅ Contador de códigos únicos
- ✅ Temporizador de sesión
- ✅ Eliminación individual de códigos
- ✅ Descarga de códigos en formato TXT
- ✅ Limpieza completa de datos

## 📱 Compatibilidad

| Función | Chrome Android | Chrome PC | Firefox | Safari |
|---------|---------------|-----------|---------|--------|
| NFC directo | ✅ | ❌ | ❌ | ❌ |
| WebSocket | ✅ | ✅ | ✅ | ✅ |
| Manual | ✅ | ✅ | ✅ | ✅ |

## 📄 Licencia

MIT
