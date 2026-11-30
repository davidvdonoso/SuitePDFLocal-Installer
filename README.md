# Suite PDF Local para Windows 📄✂️✍️📑📄🖨️

Une, recorta, firma, convierte Office, exporta/protege e imprime PDFs. Todo funciona en local: tus archivos nunca salen del ordenador.

## Descargar

Ve a la pestaña [**Releases**](https://github.com/davidvdonoso/SuitePDFLocal-Installer/releases) y descarga:

| Archivo | Qué es |
|---|---|
| `SuitePDFLocal-Setup-1.1.0.exe` | **Instalador** (recomendado): asistente gráfico, se instala en tu perfil sin pedir permisos de administrador, crea accesos y entrada en Configuración > Aplicaciones, con desinstalador propio. |
| `SuitePDFLocal-Portable-1.1.0.zip` | **Versión portable**: descomprime y ejecuta `SuitePDFLocal/SuitePDFLocal.exe`, sin instalar nada. |

También puedes descargarlos directamente de este repositorio (están subidos como archivos).

## Instalación

1. Ejecuta `SuitePDFLocal-Setup-1.1.0.exe` y sigue el asistente (Bienvenida → Carpeta → Opciones → Instalando → Fin).
2. Opciones: modo **Ligero** (usa tu Python instalado) o **Completa** (ejecutables compilados).
3. Opcional: marca asociar archivos `.pdf` para abrirlos con Suite PDF Local.

Al no estar firmado con certificado de código, Windows SmartScreen avisará de «origen desconocido» la primera vez: es lo normal en software sin firmar.

## Requisitos

- Windows 10/11 de 64 bits con WebView2 (viene con Windows y Edge actuales).
- Para convertir Office a PDF con texto seleccionable necesitas el backend opcional con LibreOffice (ver documentación del proyecto).

## Versiones

- **v1.1.0**: seis herramientas en una (unir, recortar con descarga directa, firmar, Office a PDF, exportar/proteger e imprimir), firma digital con certificado, OCR multiidioma y protección con contraseña.
