Generator FPS es una utilidad de optimización gráfica diseñada para multiplicar la tasa de fotogramas (FPS) y mejorar la nitidez visual en tiempo real. Mediante algoritmos de estimación de flujo óptico (Optical Flow) e interpolación neuronal ligera, la aplicación sintetiza fotogramas intermedios entre imágenes consecutivas renderizadas por la GPU.
Está pensada para desbloquear la máxima fluidez en monitores de alta tasa de refresco (120 Hz – 240 Hz+), brindando soporte universal a videojuegos antiguos, emuladores y títulos modernos que carecen de integración nativa con tecnologías de generación de fotogramas.

✨ Características Principales

• Interpolación de Fotogramas Multi-Factor: Modos seleccionables de generación 2x (duplicación) y 3x (triplicación) con detección automática de cambios de escena para evitar parpadeos (flickering).
• Reescalado Espacial Integrado: Ejecuta aplicaciones a resoluciones inferiores y las escala a pantalla completa mediante algoritmos de nitidez adaptativa (CAS / FSR), reduciendo el cuello de botella en la GPU.
• Independencia del Motor Gráfico: Opera a nivel de composición de ventana y captura de pantalla, sin necesidad de modificar archivos del juego ni inyectar DLLs invasivas.
• Gestión de Perfiles por Ejecutable: Detección automática de procesos activos para aplicar configuraciones personalizadas de multiplicador, límite de FPS y sincronización vertical.
• Telemetría en Tiempo Real: Superposición (overlay) minimalista con métricas de FPS base, FPS interpolados, tiempo de fotograma (frametime) y carga de GPU.

🧠 Arquitectura y Funcionamiento

El pipeline de procesamiento sigue tres etapas críticas de baja sobrecarga:
1. Captura de Fotogramas (Capture API): Obtención directa del framebuffer mediante Windows Graphics Capture y DXGI Desktop Duplication.
2. Estimación de Movimiento (Optical Flow Pass): Cálculo de vectores de movimiento bidireccionales entre el fotograma \(T_{n-1}\) y \(T_{n}\) utilizando compute shaders HLSL optimizados.
3. Síntesis y Presentación (Frame Synthesis): Reconstrucción del fotograma intermedio \(T_{n-0.5}\) y envío sincronizado a la cola de presentación de pantalla.

Modo	Multiplicador	FPS Base Mínimos Recomendados	Impacto en Latencia	Uso Ideal
Estándar (2x)
	x2	40 – 60 FPS	Bajo	Juegos de aventura, RPG, emuladores
Fluido (3x)
	x3	50 – 60 FPS	Moderado	Monitores de 144 Hz / 240 Hz
Solo Reescalado
	x1	30+ FPS	Nulo	Equipos de bajos recursos / portátiles


📋 Requisitos del Sistema

• Sistema Operativo: Windows 10 (versión 2004 o superior) / Windows 11 (64-bit)
• API Gráfica: GPU compatible con DirectX 12 o Vulkan 1.2+ (NVIDIA GTX 1060 / AMD RX 580 / Intel Arc o superior)
• Memoria: 8 GB RAM / 2 GB VRAM mínimo
• Pantalla: Monitor con tasa de refresco de 120 Hz o superior recomendado para percibir la mejora.

🚀 Instalación


Opción 1: Descarga directa (Recomendada)

1. Dirígete a la pestaña de Releases en este repositorio.
2. Descarga el archivo comprimido HyperFrame-v1.0.0-win64.zip.
3. Extrae el contenido en una carpeta dedicada y ejecuta HyperFrame.exe.

Opción 2: Mediante gestor de paquetes (Winget)

bash
winget install HyperFrame.HyperFrame
Usa el código con precaución.

🎮 Guía de Uso

1. Inicia el videojuego y configúralo en modo Ventana o Ventana sin bordes (Borderless Windowed).
2. Paso crítico: Limita los FPS internos del juego (o mediante el panel de control de tu GPU) a la mitad de la tasa de refresco de tu monitor (por ejemplo, 60 FPS para un monitor de 120 Hz), dejando un margen de uso de GPU del 10-15%.
3. Abre HyperFrame, selecciona el perfil de generación (2x o 3x) y haz clic en Iniciar.
4. Puedes activar o desactivar la generación en cualquier momento dentro del juego usando el atajo global Ctrl + Alt + F.

🛠️ Compilación desde el Código Fuente

Si deseas compilar el proyecto localmente para desarrollo o auditoría:

Prerrequisitos

• Visual Studio 2022 (con soporte para C++20)
• CMake 3.22 o superior
• Windows 11 SDK (10.0.22621.0 o superior)

Pasos

bash
# 1. Clonar el repositorio
git clone https://github.com/hyperframe-dev/HyperFrame.git
cd HyperFrame

# 2. Configurar el proyecto con CMake
cmake -B build -DCMAKE_BUILD_TYPE=Release

# 3. Compilar los binarios
cmake --build build --config Release
Usa el código con precaución.

⚠️ Limitaciones Conocidas

• Latencia de Entrada (Input Lag): Los fotogramas generados son puramente visuales y no procesan entradas de teclado o ratón. No se recomienda su uso en shooters competitivos en línea.
• Artefactos en Interfaz (HUD): Elementos estáticos de alto contraste sobre fondos en movimiento rápido pueden presentar ligeras distorsiones si los FPS base caen por debajo de 35.
• Modo Pantalla Completa Exclusiva: No compatible; el juego debe ejecutarse en modo ventana o ventana sin bordes.

🗺️ Hoja de Ruta (Roadmap)

• [x] Motor base de interpolación 2x mediante compute shaders.
• [x] Soporte para reescalado espacial adaptativo (FSR 1.0 / CAS).
• [x] Interfaz gráfica con gestión de perfiles por aplicación.
• [ ] Soporte para generación 4x dinámica.
• [ ] Integración con NVIDIA Reflex / AMD Anti-Lag para mitigación de latencia.
• [ ] Soporte nativo para Wayland en Linux.

🤝 Contribuciones

Las contribuciones de la comunidad son bienvenidas. Para colaborar con el proyecto:
1. Haz un Fork del repositorio.
2. Crea una rama para tu característica (git checkout -b feat/mejora-shaders).
3. Realiza tus commits siguiendo el estándar Conventional Commits (git commit -m 'feat: optimiza shader de flujo óptico').
4. Sube los cambios a tu rama (git push origin feat/mejora-shaders).
5. Abre un Pull Request detallando las mejoras implementadas.
