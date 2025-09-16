# Sistema de Planificación Inteligente de Rutas en Turismos Compartidos para la Comunidad de Madrid
## Trabajo de Fin de Máster

### Información del Proyecto
**Título:** Sistema de Planificación Inteligente de Rutas en Turismos Compartidos para la Comunidad de Madrid
**Tipo:** Trabajo de Fin de Máster  
**Área:** Inteligencia Artificial aplicada a Sistemas de Transporte Inteligentes  
**Tecnologías:** Programación Lineal Entera (ILP) + Aprendizaje por Refuerzo (RL)

---

## Resumen Ejecutivo

Este trabajo de fin de máster presenta un sistema innovador de planificación inteligente de rutas para turismos compartidos (ridesharing) específicamente diseñado para la Comunidad de Madrid. El sistema implementa un **algoritmo híbrido** que combina técnicas de **Programación Lineal Entera (ILP)** y **Aprendizaje por Refuerzo (RL)** para optimizar el emparejamiento entre conductores y pasajeros, maximizando la eficiencia del transporte compartido mientras minimiza los costes operacionales y el impacto ambiental.

La solución desarrollada procesa datos geoespaciales reales de la red viaria madrileña, genera datos sintéticos de rutas y peticiones de viaje, y aplica técnicas de inteligencia artificial para encontrar emparejamientos óptimos que beneficien tanto a conductores como a pasajeros.

## Objetivos del Proyecto

### Objetivo Principal
Desarrollar un sistema inteligente que optimice el emparejamiento de rutas entre conductores y pasajeros en la Comunidad de Madrid, mejorando la eficiencia del transporte compartido mediante técnicas de inteligencia artificial.

### Objetivos Específicos
1. **Extracción y procesamiento** de datos geoespaciales reales de la red viaria de la Comunidad de Madrid
2. **Generación de datos sintéticos** realistas de rutas de conductores y solicitudes de pasajeros
3. **Implementación de algoritmos de optimización** combinando programación lineal y aprendizaje por refuerzo
4. **Evaluación comparativa** del rendimiento de diferentes enfoques algorítmicos
5. **Análisis de métricas** de eficiencia, ahorro de tiempo y distancia

## Metodología y Arquitectura del Sistema

### Componentes Principales

#### 1. Extracción de Datos Geoespaciales
- **Tecnología:** OSMnx + OpenStreetMap
- **Funcionalidad:** Extracción de la red viaria completa de la Comunidad de Madrid
- **Procesamiento:** Generación de grafo ponderado con distancias y tiempos de viaje
- **Identificación:** Zonas residenciales para generación realista de puntos origen/destino

#### 2. Generador de Datos Sintéticos
**Rutas de Conductores:**
- Identificación única del conductor
- Información del vehículo (matrícula, capacidad 1-4 pasajeros)
- Rutas origen-destino calculadas con NetworkX
- Horarios de salida y llegada estimados
- Coordenadas geográficas de la ruta completa

**Solicitudes de Pasajeros:**
- Identificación de la petición de viaje
- Información del pasajero
- Rutas origen-destino independientes
- Horarios preferidos con ventanas de flexibilidad (±30 minutos)
- Preferencias de viaje

#### 3. Algoritmo de Programación Lineal Entera (ILP)
**Formulación Matemática:**
- **Función Objetivo:** Maximización del beneficio total del sistema
- **Variables:** Decisiones binarias de emparejamiento conductor-pasajero
- **Criterios de Optimización:**
  - Minimización de diferencias temporales
  - Minimización de distancias adicionales de recogida/entrega
  - Maximización de la utilización de capacidad vehicular

**Restricciones:**
- Un pasajero ↔ máximo un conductor
- Capacidad vehicular no excedida
- Cumplimiento de ventanas temporales
- Restricciones de radio geográfico (3 km máximo)

#### 4. Algoritmo de Aprendizaje por Refuerzo (PPO)
**Entorno Personalizado (OpenAI Gym):**
- **Espacio de Estados:** Vector de 10 características (compatibilidad geográfica, diferencias temporales, capacidades, progreso)
- **Espacio de Acciones:** Decisiones binarias {emparejar, no emparejar}
- **Función de Recompensa:** Beneficio del emparejamiento con penalizaciones por decisiones inválidas

**Algoritmo PPO (Proximal Policy Optimization):**
- Red neuronal: Perceptrón multicapa (MlpPolicy)
- Arquitectura estable y eficiente para emparejamiento secuencial

#### 5. Sistema Híbrido ILP + RL
**Flujo de Integración:**
1. **Fase ILP:** Generación de emparejamientos matemáticamente óptimos
2. **Fase RL:** Refinamiento mediante modelo entrenado para capturar patrones complejos
3. **Combinación:** Fusión inteligente respetando restricciones de capacidad
4. **Validación:** Verificación secuencial de restricciones finales

## Tecnologías y Herramientas

### Stack Tecnológico
- **Lenguaje Principal:** Python 3.x
- **Entorno de Desarrollo:** Jupyter Notebook
- **Control de Versiones:** Git

### Librerías Principales
| Categoría | Librería | Propósito |
|-----------|----------|-----------|
| **Datos Geoespaciales** | OSMnx, GeoPandas | Extracción y procesamiento de redes viarias |
| **Análisis de Grafos** | NetworkX | Cálculo de rutas y análisis topológico |
| **Optimización** | PuLP | Resolución de problemas de programación lineal |
| **Aprendizaje por Refuerzo** | Stable Baselines3, OpenAI Gym | Implementación de algoritmos RL |
| **Procesamiento de Datos** | Pandas, NumPy | Manipulación y análisis de datasets |
| **Visualización** | Matplotlib | Generación de gráficos y mapas |
| **Datos Sintéticos** | Faker | Generación de información realista |
| **Cálculos Científicos** | SciPy | Operaciones matemáticas avanzadas |

## Estructura del Proyecto

```
HybridPairingAlgorithm/
├── 📓 ILP + RL TFM.ipynb           # Notebook principal con implementación completa
├── 📄 README.md                    # Documentación del proyecto
├── 📜 LICENSE                      # Licencia del proyecto
├── drivers_data.csv            # Dataset de conductores (5,000 rutas)
├── requests_data.csv           # Dataset de solicitudes (10,000 peticiones)
├── final_matches.csv           # Emparejamientos híbridos ILP+RL
├── ilp_matches.csv             # Emparejamientos solo con ILP
├── rl_improved_matches.csv     # Emparejamientos solo con RL
├── ridesharing_ppo_model.zip   # Modelo PPO entrenado (100k pasos)
└── 🗃️ cache/                       # Cache de consultas geoespaciales OSM
```

⚠️ **Archivos Grandes No Incluidos:**
- `road_network.graphml` (176MB): Red de carreteras - Excede límite de GitHub
- `cache/*.json` (>50MB): Archivos de caché OSM - Por limitaciones de tamaño

## Resultados y Evaluación

### Métricas de Rendimiento Evaluadas

1. **Tasa de Emparejamiento:** Porcentaje de solicitudes de pasajeros satisfechas
2. **Eficiencia de Rutas:** Reducción en distancia total recorrida
3. **Ahorro Temporal:** Tiempo total ahorrado por pasajeros
4. **Coste Adicional:** Tiempo/distancia extra para conductores
5. **Utilización de Capacidad:** Aprovechamiento de asientos disponibles
6. **Beneficio Económico:** Función objetivo del algoritmo ILP

### Comparativa de Algoritmos

| Enfoque | Ventajas | Limitaciones | Caso de Uso Óptimo |
|---------|----------|--------------|-------------------|
| **ILP Solo** | • Solución matemáticamente óptima<br>• Garantías de optimalidad<br>• Manejo preciso de restricciones | • Escalabilidad limitada<br>• Tiempo de cómputo elevado<br>• Rigidez ante cambios dinámicos | Problemas de tamaño pequeño-mediano con restricciones complejas |
| **RL Solo** | • Alta escalabilidad<br>• Adaptabilidad a patrones<br>• Aprendizaje continuo | • Sin garantías de optimalidad<br>• Requiere entrenamiento extenso<br>• Posible inestabilidad inicial | Sistemas dinámicos de gran escala con patrones variables |
| **Híbrido ILP+RL** | • **Combina optimalidad y escalabilidad**<br>• **Aprovecha fortalezas de ambos**<br>• **Flexibilidad y robustez** | • Complejidad de implementación<br>• Tiempo de desarrollo mayor | **Sistemas de producción que requieren alta calidad y escalabilidad** |

## Contribuciones Científicas y Técnicas

### Aportaciones Principales

1. **Algoritmo Híbrido Innovador**
   - Primera implementación documentada que combina ILP y RL para ridesharing urbano
   - Metodología de integración secuencial que preserva optimalidad y mejora escalabilidad
   - Framework generalizable a otras ciudades y regiones

2. **Modelo Geoespacial Realista**
   - Uso de datos reales de OpenStreetMap para la Comunidad de Madrid
   - Incorporación de características topográficas y de tráfico reales
   - Generación de datasets sintéticos con distribuciones realistas

3. **Entorno de RL Especializado**
   - Diseño de espacio de estados específico para ridesharing
   - Función de recompensa que balancea múltiples objetivos
   - Integración efectiva con restricciones de optimización

4. **Evaluación Exhaustiva**
   - Metodología completa de análisis comparativo
   - Métricas multidimensionales de rendimiento
   - Visualizaciones geoespaciales para análisis cualitativo

## Instalación y Ejecución

### Requisitos del Sistema

```
Sistema Operativo: Linux/Windows/macOS
Python: 3.8 o superior
RAM: 8GB mínimo recomendado
Almacenamiento: 2GB libres
Conectividad: Internet (para descarga de datos OSM)
```

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/SrPeseta/HybridPairingAlgorithm.git
cd HybridPairingAlgorithm

# Crear entorno virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate     # Windows

# Instalar dependencias
pip install osmnx networkx geopandas numpy pandas matplotlib
pip install faker pulp gym scipy stable-baselines3 shapely

# Ejecutar Jupyter
jupyter notebook "ILP + RL TFM.ipynb"
```

### Ejecución del Sistema

1. **Abrir el notebook:** `ILP + RL TFM.ipynb`
2. **Ejecutar celdas secuencialmente** (tiempo estimado: 12 horas)
3. **Revisar resultados:** Los archivos se generan automáticamente en el directorio principal

**Flujo de Ejecución:**
1. Extracción de red viaria
2. Generación de datos sintéticos
3. Entrenamiento del modelo RL
4. Ejecución del algoritmo híbrido
5. Generación de visualizaciones y análisis

## Trabajo Futuro y Extensiones

### Líneas de Investigación Propuestas

1. **🚀 Optimización en Tiempo Real**
   - Adaptación para procesamiento de alta frecuencia
   - Integración con sistemas de tráfico dinámico
   - Algoritmos de reoptimización continua

2. **📊 Enfoques Multiobjetivo**
   - Optimización simultánea de múltiples criterios
   - Algoritmos evolutivos multiobjetivo
   - Técnicas de toma de decisiones multicriterio

3. **🌐 Integración IoT y Big Data**
   - Incorporación de sensores de tráfico en tiempo real
   - Análisis de datos históricos de movilidad
   - Predicción de demanda basada en patrones

4. **🧠 Técnicas de ML Avanzadas**
   - Redes neuronales graph-based para rutas
   - Algoritmos de deep reinforcement learning
   - Técnicas de transfer learning entre ciudades

5. **✅ Validación Empírica**
   - Pruebas piloto con usuarios reales
   - Estudios de aceptación y usabilidad
   - Análisis de impacto ambiental real


---

## Información de Contacto

**Institución:** Universidad Internacional de la Rioja
**Programa:** Máster en Inteligencia Artificial 
**Director/a del TFM:** Almudena Ruiz Iniesta  
**Año Académico:** 2025

---

*Este trabajo forma parte del Trabajo de Fin de Máster presentado para optar al título en el programa de Máster en Inteligencia Artificial de la Universidad Internacional de la Rioja. El código fuente y la documentación están disponibles bajo los términos especificados en el archivo LICENSE.*
