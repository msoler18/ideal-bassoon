# 📚 CONCEPTOS_IA.MD - Lista Completa de Conceptos Teóricos

> **Última actualización:** 06 de enero, 2026  
> **Conceptos totales:** 150+  
> **Conceptos estudiados:** 0/150+

---

## 🎯 CÓMO USAR ESTE ARCHIVO

### Paso 1: Copia el Prompt para Gemini
Este prompt está diseñado para que Gemini te explique cada concepto con pensamiento visual:

```
Actúa como un profesor de programación de Harvard, Stanford y MIT que enseña conceptos con pensamiento visual. Tu objetivo es ayudarme a entender y dibujar el concepto "{AQUÍ EL CONCEPTO}" en un lienzo en blanco para poder explicárselo a alguien invisible.

🎓 1. Enfoque Harvard — Comprensión profunda
* Explica el concepto en lenguaje simple y humano.
* Usa una analogía visual que yo pueda dibujar (por ejemplo, "piensa en una caja que guarda otra caja").
* Añade una pregunta que invite a razonar o comparar, tipo: "¿qué diferencia hay entre esto y X?".

🚀 2. Enfoque Stanford — Creatividad aplicada
* Propón un ejemplo dummy y una pequeña escena o historia visualizable (como un sketch mental).
* Describe cómo lo dibujaría: formas, flechas, conexiones, flujos.
* Si ayuda, sugiere un diagrama ASCII o una guía de composición: [Usuario] → [Función] → [Resultado]

⚙️ 3. Enfoque MIT — Aprender haciendo
* Da un ejemplo de código paso a paso, explicando cada línea.
* Señala cómo cada parte del código se podría representar visualmente (bloques, flujo de datos, dependencias).
* Añade buenas prácticas y errores comunes.
* Incluye casos de uso reales y una versión ligeramente más avanzada.

🎨 4. Pensamiento visual (mi parte activa)
* Guíame para dibujar el concepto en mi lienzo:
   * ¿Qué elementos debo incluir (cajas, flechas, nodos, loops)?
   * ¿Qué debería ir en el centro del dibujo?
   * ¿Qué colores o símbolos puedo usar para diferenciar procesos, datos y acciones?
* Al final, pídeme que explique en voz alta mi dibujo para verificar comprensión.

5. Ejemplos y casos reales de uso

🧩 6. Cierre reflexivo
* Resume el concepto en una frase tipo mantra.
* Propón un mini reto visual o de código para aplicar el concepto.
* Cierra con una pregunta crítica ("¿qué cambiaría si este concepto no existiera en el lenguaje?").

Formato de salida:
* Títulos y subtítulos claros
* Texto + diagramas ASCII
* Código con comentarios
* Instrucciones visuales paso a paso
* Si son arquitecturas, dame ejemplos de tecnologías con las que se puede usar. Por ejemplo si es SPA (aws lambda)
```

### Paso 2: Reemplaza {AQUÍ EL CONCEPTO}
Toma cualquier concepto de la lista de abajo y reemplázalo en el prompt.

### Paso 3: Dibuja en tu Lienzo
Mientras Gemini explica, dibuja el concepto en papel o pizarra.

### Paso 4: Marca como Estudiado
Marca ✅ el concepto cuando lo hayas dibujado y explicado en voz alta.

---

## 📋 ORGANIZACIÓN POR FASES

Los conceptos están organizados en el mismo orden que los ejercicios prácticos en `context_ia.md`.

**Recomendación:** Estudia el concepto teórico ANTES o DURANTE el ejercicio práctico correspondiente.

---

# 📘 FASE 1: PYTHON + MATH FUNDAMENTALS

## 🔢 Matemáticas Básicas (Ciclo 0)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 1 | Vectores y Escalares | Datos en ML son vectores | Base de todo en ML | ⏳ |
| 2 | Matrices | Operaciones en batch | Weights en redes neuronales | ⏳ |
| 3 | Producto Punto (Dot Product) | Similaridad entre vectores | Attention, embeddings | ⏳ |
| 4 | Producto Matricial | Forward pass en NNs | Core de deep learning | ⏳ |
| 5 | Transpose | Reorganizar dimensiones | Backpropagation | ⏳ |
| 6 | Norma de un Vector | Magnitud | Normalización, regularización | ⏳ |
| 7 | Eigenvalues y Eigenvectors | Componentes principales | PCA, análisis de datos | ⏳ |

## 🐍 NumPy Fundamentals (Ciclo 1)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 8 | ndarray | Estructura de datos core | Todo en ML usa arrays | ⏳ |
| 9 | Shape y Reshape | Cambiar dimensiones | Preparar datos para modelos | ⏳ |
| 10 | Indexing y Slicing | Acceder a datos | Filtrar y seleccionar | ⏳ |
| 11 | Broadcasting | Operaciones sin loops | Eficiencia computacional | ⏳ |
| 12 | Vectorization | Evitar loops | Performance crítica | ⏳ |
| 13 | np.dot vs @ operator | Productos matriciales | Forward/backward pass | ⏳ |
| 14 | Axis parameter | Operaciones por dimensión | Reducir dimensiones | ⏳ |

## 📊 Pandas Fundamentals (Ciclo 2)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 15 | Series | Estructura 1D | Feature individual | ⏳ |
| 16 | DataFrame | Estructura 2D | Dataset completo | ⏳ |
| 17 | loc vs iloc | Indexing robusto | Seleccionar datos | ⏳ |
| 18 | GroupBy | Agregaciones | Feature engineering | ⏳ |
| 19 | Merge y Join | Combinar datasets | Data preparation | ⏳ |
| 20 | Valores Nulos (NaN) | Datos faltantes | Data cleaning | ⏳ |
| 21 | One-Hot Encoding | Categorías a números | Preparar features | ⏳ |

## 📈 Matplotlib/Seaborn (Ciclo 3)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 22 | Figure y Axes | Estructura de gráficas | Visualizar resultados | ⏳ |
| 23 | Line Plot | Tendencias | Loss curves | ⏳ |
| 24 | Scatter Plot | Relaciones | Feature relationships | ⏳ |
| 25 | Histogram | Distribuciones | Entender datos | ⏳ |
| 26 | Heatmap | Matrices | Confusion matrix, correlations | ⏳ |
| 27 | Subplots | Múltiples gráficas | Comparar experimentos | ⏳ |

## 📐 Estadística (Ciclo 4)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 28 | Media (Mean) | Tendencia central | Feature normalization | ⏳ |
| 29 | Mediana | Tendencia robusta | Outliers | ⏳ |
| 30 | Desviación Estándar | Dispersión | Normalización | ⏳ |
| 31 | Varianza | Dispersión al cuadrado | Feature variance | ⏳ |
| 32 | Distribución Normal | Gaussiana | Inicialización de pesos | ⏳ |
| 33 | Covarianza | Relación entre variables | Feature correlation | ⏳ |
| 34 | Correlación | Relación normalizada | Feature selection | ⏳ |
| 35 | P-value | Significancia estadística | A/B testing | ⏳ |
| 36 | Hypothesis Testing | Validar hipótesis | Experimentos ML | ⏳ |

## ∇ Cálculo (Ciclo 5)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 37 | Derivada | Tasa de cambio | Gradientes | ⏳ |
| 38 | Derivada Parcial | Cambio respecto a una variable | Backpropagation | ⏳ |
| 39 | Gradiente | Vector de derivadas parciales | Optimization | ⏳ |
| 40 | Chain Rule | Derivadas compuestas | Backprop en layers | ⏳ |
| 41 | Gradient Descent | Optimización iterativa | Entrenar modelos | ⏳ |
| 42 | Learning Rate | Tamaño de paso | Hyperparameter crítico | ⏳ |
| 43 | Local vs Global Minimum | Mínimos | Convergencia | ⏳ |

---

# 📗 FASE 2: MACHINE LEARNING TRADICIONAL

## 🎯 ML Fundamentals (Ciclo 6)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 44 | Supervised Learning | Aprender con etiquetas | Mayoría de aplicaciones | ⏳ |
| 45 | Unsupervised Learning | Aprender sin etiquetas | Clustering, PCA | ⏳ |
| 46 | Feature | Variable de entrada | Input del modelo | ⏳ |
| 47 | Label | Variable objetivo | Output del modelo | ⏳ |
| 48 | Training Set | Datos para entrenar | Aprender patrones | ⏳ |
| 49 | Test Set | Datos para evaluar | Medir generalización | ⏳ |
| 50 | Validation Set | Datos para ajustar | Hyperparameter tuning | ⏳ |
| 51 | Overfitting | Memorizar en vez de aprender | Problema común | ⏳ |
| 52 | Underfitting | No aprender lo suficiente | Modelo muy simple | ⏳ |
| 53 | Bias-Variance Tradeoff | Balance error-complejidad | Diseño de modelos | ⏳ |

## 📉 Regresión (Ciclo 6)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 54 | Regresión Lineal | Predecir valores continuos | Baseline model | ⏳ |
| 55 | Función de Costo (Loss) | Medir error | Optimización | ⏳ |
| 56 | MSE (Mean Squared Error) | Loss para regresión | Penaliza errores grandes | ⏳ |
| 57 | MAE (Mean Absolute Error) | Loss alternativo | Robusto a outliers | ⏳ |
| 58 | R² (R-squared) | Calidad del ajuste | Métrica de regresión | ⏳ |
| 59 | Normal Equation | Solución analítica | Alternativa a gradient descent | ⏳ |
| 60 | Feature Scaling | Normalizar features | Convergencia más rápida | ⏳ |

## 🎲 Clasificación (Ciclo 7)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 61 | Logistic Regression | Clasificación binaria | Base de clasificación | ⏳ |
| 62 | Sigmoid Function | Probabilidad 0-1 | Activación clásica | ⏳ |
| 63 | Cross-Entropy Loss | Loss para clasificación | Mide incertidumbre | ⏳ |
| 64 | Decision Boundary | Frontera de decisión | Separar clases | ⏳ |
| 65 | K-Nearest Neighbors (KNN) | Clasificación por vecinos | Algoritmo simple | ⏳ |
| 66 | Distance Metrics | Medir similaridad | KNN, clustering | ⏳ |
| 67 | Confusion Matrix | Matriz de confusión | Analizar errores | ⏳ |
| 68 | Accuracy | % correctos | Métrica básica | ⏳ |
| 69 | Precision | Exactitud positivos | Evitar falsos positivos | ⏳ |
| 70 | Recall (Sensitivity) | Capturar positivos | Evitar falsos negativos | ⏳ |
| 71 | F1-Score | Balance precision-recall | Métrica balanceada | ⏳ |

## 🌳 Árboles y Ensembles (Ciclo 8)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 72 | Decision Tree | Árbol de decisiones | Modelo interpretable | ⏳ |
| 73 | Gini Impurity | Medir pureza | Criterio de split | ⏳ |
| 74 | Information Gain | Ganancia de información | Criterio alternativo | ⏳ |
| 75 | Pruning | Podar árbol | Evitar overfitting | ⏳ |
| 76 | Random Forest | Ensemble de árboles | Modelo robusto | ⏳ |
| 77 | Bagging | Bootstrap aggregating | Reduce varianza | ⏳ |
| 78 | Boosting | Ensemble secuencial | XGBoost, LightGBM | ⏳ |
| 79 | Feature Importance | Importancia de features | Feature selection | ⏳ |

## 🎯 SVM (Ciclo 9)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 80 | Support Vector Machine | Clasificación potente | Margin maximization | ⏳ |
| 81 | Hyperplane | Plano separador | Decision boundary | ⏳ |
| 82 | Margin | Distancia a hyperplane | Maximizar separación | ⏳ |
| 83 | Support Vectors | Puntos críticos | Definen hyperplane | ⏳ |
| 84 | Kernel Trick | Proyectar a dimensión alta | Datos no lineales | ⏳ |
| 85 | RBF Kernel | Kernel gaussiano | Kernel más común | ⏳ |
| 86 | C Parameter | Regularización | Soft vs hard margin | ⏳ |

## 🔍 Clustering (Ciclo 10)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 87 | K-Means | Clustering clásico | Agrupar datos | ⏳ |
| 88 | Centroid | Centro de cluster | Representante del grupo | ⏳ |
| 89 | Elbow Method | Elegir K óptimo | Determinar # clusters | ⏳ |
| 90 | Silhouette Score | Calidad de clustering | Métrica de cohesión | ⏳ |
| 91 | DBSCAN | Density-based clustering | Detecta outliers | ⏳ |
| 92 | Hierarchical Clustering | Clustering jerárquico | Dendrogram | ⏳ |

## 📐 Dimensionality Reduction (Ciclo 11)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 93 | PCA (Principal Component Analysis) | Reducir dimensiones | Visualización, performance | ⏳ |
| 94 | Principal Components | Direcciones de varianza | Nuevos ejes | ⏳ |
| 95 | Explained Variance | Varianza capturada | Elegir # componentes | ⏳ |
| 96 | t-SNE | Visualización no-lineal | Explorar datos | ⏳ |
| 97 | UMAP | Alternativa moderna a t-SNE | Más rápido | ⏳ |

## ✅ Evaluación (Ciclo 12)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 98 | Cross-Validation | Validación robusta | Evitar overfitting | ⏳ |
| 99 | K-Fold | Particionar datos | CV más común | ⏳ |
| 100 | Stratified Split | Mantener distribución | Clases desbalanceadas | ⏳ |
| 101 | ROC Curve | Trade-off TP vs FP | Visualizar performance | ⏳ |
| 102 | AUC (Area Under Curve) | Métrica de clasificación | Resumir ROC | ⏳ |
| 103 | Grid Search | Buscar hyperparameters | Optimización exhaustiva | ⏳ |
| 104 | Random Search | Buscar aleatoriamente | Más eficiente | ⏳ |

---

# 📙 FASE 3: DEEP LEARNING

## 🧠 Neural Networks (Ciclo 13)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 105 | Perceptrón | Neurona artificial | Building block | ⏳ |
| 106 | Activation Function | Introducir no-linealidad | Aprender patrones complejos | ⏳ |
| 107 | ReLU | Rectified Linear Unit | Activación más común | ⏳ |
| 108 | Sigmoid | Función sigmoide | Output 0-1 | ⏳ |
| 109 | Tanh | Tangente hiperbólica | Output -1 a 1 | ⏳ |
| 110 | Softmax | Probabilidades multiclase | Output layer clasificación | ⏳ |
| 111 | Forward Propagation | Pasar datos hacia adelante | Hacer predicciones | ⏳ |
| 112 | Backpropagation | Propagar error hacia atrás | Entrenar redes | ⏳ |
| 113 | Weight Initialization | Inicializar pesos | Convergencia | ⏳ |
| 114 | Vanishing Gradient | Gradientes muy pequeños | Problema en RNNs | ⏳ |
| 115 | Exploding Gradient | Gradientes muy grandes | Inestabilidad | ⏳ |

## 🔧 TensorFlow/Keras (Ciclo 14)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 116 | Tensor | Array multidimensional | Estructura de datos | ⏳ |
| 117 | Sequential API | Modelo secuencial | API más simple | ⏳ |
| 118 | Functional API | Modelo flexible | Arquitecturas complejas | ⏳ |
| 119 | Dense Layer | Fully connected | Layer más básico | ⏳ |
| 120 | Dropout | Regularización | Evitar overfitting | ⏳ |
| 121 | Batch Normalization | Normalizar activaciones | Entrenar más rápido | ⏳ |
| 122 | Optimizer | Algoritmo de optimización | Adam, SGD, RMSprop | ⏳ |
| 123 | Learning Rate Schedule | Ajustar LR | Convergencia | ⏳ |
| 124 | Callback | Hook durante entrenamiento | EarlyStopping, ModelCheckpoint | ⏳ |
| 125 | TensorBoard | Visualizar entrenamiento | Debugging | ⏳ |

## 🖼️ Convolutional Neural Networks (Ciclo 15)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 126 | Convolution | Operación de convolución | Detectar patrones | ⏳ |
| 127 | Filter/Kernel | Filtro convolucional | Feature detector | ⏳ |
| 128 | Feature Map | Mapa de características | Output de convolution | ⏳ |
| 129 | Stride | Paso de la convolución | Reducir dimensiones | ⏳ |
| 130 | Padding | Rellenar bordes | Mantener dimensiones | ⏳ |
| 131 | Pooling | Reducir dimensionalidad | Max/Average pooling | ⏳ |
| 132 | CNN Architecture | Arquitectura CNN | LeNet, VGG, ResNet | ⏳ |
| 133 | Transfer Learning | Usar modelos pre-entrenados | Aprovechar conocimiento | ⏳ |
| 134 | Fine-tuning | Ajustar modelo pre-entrenado | Adaptar a tu problema | ⏳ |
| 135 | Data Augmentation | Aumentar datos | Más ejemplos sin recolectar | ⏳ |

## 📹 Recurrent Neural Networks (Ciclo 17)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 136 | RNN | Recurrent Neural Network | Procesar secuencias | ⏳ |
| 137 | Hidden State | Estado oculto | Memoria de la red | ⏳ |
| 138 | LSTM | Long Short-Term Memory | Memorizar largo plazo | ⏳ |
| 139 | GRU | Gated Recurrent Unit | LSTM simplificado | ⏳ |
| 140 | Sequence-to-Sequence | Secuencia a secuencia | Traducción, chatbots | ⏳ |
| 141 | Time Series | Series temporales | Predicción de stock, clima | ⏳ |

---

# 📕 FASE 4: NLP + LLMs

## 📝 NLP Fundamentals (Ciclo 18)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 142 | Tokenization | Dividir texto en tokens | Preprocesamiento NLP | ⏳ |
| 143 | Stopwords | Palabras comunes | Filtrar ruido | ⏳ |
| 144 | Stemming | Raíz de palabras | Reducir vocabulario | ⏳ |
| 145 | Lemmatization | Forma canónica | Mejor que stemming | ⏳ |
| 146 | Bag of Words | Contar palabras | Feature engineering NLP | ⏳ |
| 147 | TF-IDF | Term Frequency-Inverse Document Frequency | Pesar importancia | ⏳ |
| 148 | Word Embeddings | Vectores de palabras | Representar semántica | ⏳ |
| 149 | Word2Vec | Embeddings clásicos | Skip-gram, CBOW | ⏳ |
| 150 | GloVe | Global Vectors | Embeddings pre-entrenados | ⏳ |

## 🤖 Transformers (Ciclo 19)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 151 | Attention Mechanism | Atención selectiva | Core de transformers | ⏳ |
| 152 | Self-Attention | Atención sobre sí mismo | Relaciones en secuencia | ⏳ |
| 153 | Multi-Head Attention | Múltiples atenciones | Captar diferentes relaciones | ⏳ |
| 154 | Query, Key, Value | Q, K, V | Mecanismo de atención | ⏳ |
| 155 | Positional Encoding | Codificar posición | Mantener orden en secuencia | ⏳ |
| 156 | Encoder-Decoder | Arquitectura transformer | BERT (encoder), GPT (decoder) | ⏳ |
| 157 | BERT | Bidirectional Encoder | Entender contexto | ⏳ |
| 158 | GPT | Generative Pre-trained Transformer | Generar texto | ⏳ |
| 159 | T5 | Text-to-Text Transfer Transformer | Framework unificado | ⏳ |

## 🚀 LLMs & APIs (Ciclo 20-21)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 160 | Large Language Model (LLM) | Modelos de lenguaje masivos | GPT-4, Claude, Gemini | ⏳ |
| 161 | Prompt Engineering | Diseñar prompts efectivos | Controlar output | ⏳ |
| 162 | Few-Shot Learning | Aprender con pocos ejemplos | In-context learning | ⏳ |
| 163 | Zero-Shot Learning | Sin ejemplos | Generalización | ⏳ |
| 164 | Chain-of-Thought | Razonamiento paso a paso | Mejorar razonamiento | ⏳ |
| 165 | Temperature | Aleatoriedad en generación | Creatividad vs determinismo | ⏳ |
| 166 | Top-p (Nucleus Sampling) | Sampleo de probabilidad | Control de diversidad | ⏳ |
| 167 | System Prompt | Prompt de sistema | Definir comportamiento | ⏳ |
| 168 | Function Calling | Llamar funciones | Tool use | ⏳ |
| 169 | Streaming | Output en tiempo real | UX mejorada | ⏳ |

## 🔗 RAG & Agents (Ciclo 22-24)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 170 | RAG (Retrieval Augmented Generation) | LLM + búsqueda | Datos actualizados | ⏳ |
| 171 | Vector Embeddings | Representación vectorial | Similaridad semántica | ⏳ |
| 172 | Similarity Search | Buscar similares | Encontrar documentos relevantes | ⏳ |
| 173 | Vector Database | Base de datos vectorial | ChromaDB, FAISS, Pinecone | ⏳ |
| 174 | Chunking | Dividir documentos | Tamaño manejable | ⏳ |
| 175 | LangChain | Framework para LLMs | Construir apps | ⏳ |
| 176 | Agent | Agente autónomo | Tomar decisiones | ⏳ |
| 177 | Tool | Herramienta para agente | Calculator, Search, etc | ⏳ |
| 178 | ReAct Prompting | Reason + Act | Razonar y actuar | ⏳ |
| 179 | CrewAI | Framework multi-agente | Orquestar agentes | ⏳ |
| 180 | Multi-Agent System | Sistema de múltiples agentes | Colaboración | ⏳ |

---

# 📓 FASE 5: MLOps + DEPLOYMENT

## 🚀 Model Serving (Ciclo 26)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 181 | Model Serialization | Guardar modelo | Pickle, joblib, SavedModel | ⏳ |
| 182 | FastAPI | Framework web | API REST para modelos | ⏳ |
| 183 | Streamlit | App interactiva | Prototipos rápidos | ⏳ |
| 184 | Gradio | Interface web | Deploy fácil en HF | ⏳ |
| 185 | REST API | Interfaz HTTP | Consumir modelo | ⏳ |
| 186 | Batch Inference | Predicciones en lote | Eficiencia | ⏳ |
| 187 | Real-time Inference | Predicciones en tiempo real | Latencia baja | ⏳ |

## 🐳 Docker & Cloud (Ciclo 27)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 188 | Docker | Containerización | Reproducibilidad | ⏳ |
| 189 | Dockerfile | Definir imagen | Build de container | ⏳ |
| 190 | Docker Compose | Multi-container | Orchestración local | ⏳ |
| 191 | Container Registry | Repositorio de imágenes | Docker Hub, GCR | ⏳ |
| 192 | Cloud Run (GCP) | Serverless containers | Deploy fácil | ⏳ |
| 193 | AWS Lambda | Funciones serverless | Event-driven | ⏳ |
| 194 | Hugging Face Spaces | Deploy gratuito | Compartir demos | ⏳ |

## 📊 Monitoring (Ciclo 28)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 195 | Logging | Registrar eventos | Debugging en producción | ⏳ |
| 196 | Metrics | Métricas de sistema | Performance, latencia | ⏳ |
| 197 | Data Drift | Cambio en distribución de datos | Detectar degradación | ⏳ |
| 198 | Model Drift | Cambio en performance del modelo | Re-entrenar | ⏳ |
| 199 | Prometheus | Sistema de métricas | Time-series DB | ⏳ |
| 200 | Grafana | Dashboard de métricas | Visualizar monitoring | ⏳ |

## 🔬 Experiment Tracking (Ciclo 29)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 201 | Experiment Tracking | Registrar experimentos | Reproducibilidad | ⏳ |
| 202 | Weights & Biases (W&B) | Plataforma de tracking | Comparar experimentos | ⏳ |
| 203 | MLflow | Framework MLOps | Tracking + registry | ⏳ |
| 204 | Model Registry | Repositorio de modelos | Versionado | ⏳ |
| 205 | Hyperparameter Visualization | Visualizar hyperparameters | Encontrar óptimos | ⏳ |
| 206 | Artifact Logging | Guardar artefactos | Modelos, plots, data | ⏳ |

## 🔄 Orchestration (Ciclo 30)

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 207 | Workflow Orchestration | Orquestar pipelines | Automatización | ⏳ |
| 208 | DAG (Directed Acyclic Graph) | Grafo de tareas | Dependencias | ⏳ |
| 209 | Apache Airflow | Orquestador popular | Pipelines complejos | ⏳ |
| 210 | N8N | Low-code automation | Workflows visuales | ⏳ |
| 211 | CI/CD for ML | Integración continua ML | Deploy automático | ⏳ |
| 212 | Pipeline | Serie de pasos | Data → Train → Deploy | ⏳ |

---

# 🎓 CONCEPTOS AVANZADOS (BONUS)

## 🔥 Advanced Deep Learning

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 213 | GANs (Generative Adversarial Networks) | Generar imágenes | Generator vs Discriminator | ⏳ |
| 214 | VAE (Variational Autoencoder) | Generar datos | Espacio latente | ⏳ |
| 215 | Diffusion Models | Estado del arte en generación | Stable Diffusion, DALL-E | ⏳ |
| 216 | Reinforcement Learning | Aprender con recompensas | AlphaGo, robótica | ⏳ |
| 217 | Q-Learning | RL básico | Tabla Q | ⏳ |
| 218 | Policy Gradient | RL avanzado | REINFORCE | ⏳ |
| 219 | Graph Neural Networks | Redes en grafos | Redes sociales, moléculas | ⏳ |

## 🛡️ AI Safety & Ethics

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 220 | Bias in AI | Sesgo en modelos | Fairness | ⏳ |
| 221 | Fairness Metrics | Medir equidad | Demographic parity | ⏳ |
| 222 | Explainability (XAI) | Explicar decisiones | LIME, SHAP | ⏳ |
| 223 | Model Interpretability | Interpretar modelos | Feature importance | ⏳ |
| 224 | Privacy-Preserving ML | ML con privacidad | Federated learning | ⏳ |
| 225 | Differential Privacy | Privacidad matemática | Proteger datos individuales | ⏳ |

## 🌐 Arquitecturas y Patterns

| # | Concepto | Por qué es importante | Relación con IA | Estado |
|---|----------|----------------------|-----------------|--------|
| 226 | Microservices | Arquitectura modular | Escalar independientemente | ⏳ |
| 227 | API Gateway | Entrada única | Routing, auth | ⏳ |
| 228 | Message Queue | Cola de mensajes | RabbitMQ, Kafka | ⏳ |
| 229 | Serverless Architecture | Sin servidor | Auto-scaling | ⏳ |
| 230 | Event-Driven Architecture | Arquitectura basada en eventos | Async processing | ⏳ |

---

# 📖 CÓMO ESTUDIAR ESTOS CONCEPTOS

## 🎯 Estrategia de Estudio

### Nivel 1: Fundamentos (Conceptos 1-43)
**Tiempo estimado:** 2-3 semanas (3h/día)
- Estos son la base matemática
- Estudia 2-3 conceptos por día
- Practica con NumPy/Pandas inmediatamente
- Dibuja TODO en tu lienzo

### Nivel 2: ML Tradicional (Conceptos 44-104)
**Tiempo estimado:** 4-6 semanas
- Implementa cada algoritmo desde cero primero
- Luego usa sklearn
- Compara ambas implementaciones
- Visualiza SIEMPRE los resultados

### Nivel 3: Deep Learning (Conceptos 105-141)
**Tiempo estimado:** 5-7 semanas
- Las matemáticas son más complejas
- Usa TensorFlow/Keras desde el principio
- Implementa una NN desde cero al menos una vez
- Experimenta con architecturas

### Nivel 4: NLP + LLMs (Conceptos 142-180)
**Tiempo estimado:** 5-6 semanas
- Área más moderna y cambiante
- Usa Hugging Face generosamente
- Construye aplicaciones reales
- Experimenta con prompts

### Nivel 5: MLOps (Conceptos 181-212)
**Tiempo estimado:** 3-4 semanas
- Enfoque práctico
- Deploy algo cada semana
- Usa Docker desde el inicio
- Publica en Hugging Face Spaces

### Nivel 6: Avanzado (Conceptos 213-230)
**Tiempo estimado:** Ongoing
- Conceptos opcionales
- Estudia según interés
- Para especialización

---

## 📅 Plan de Estudio Recomendado

### Semana Tipo (3h/día)
```
Lunes:
- 1h: Estudiar 2 conceptos teóricos con Gemini (dibujar)
- 2h: Ejercicio práctico con Claude (implementar)

Martes:
- 1h: Estudiar 2 conceptos teóricos con Gemini
- 2h: Ejercicio práctico con Claude

Miércoles:
- 1h: Estudiar 2 conceptos teóricos con Gemini
- 2h: Ejercicio práctico con Claude

Jueves:
- 3h: RETO integrador (combinar 3 ejercicios)

Viernes:
- 1h: Revisar conceptos de la semana
- 2h: Documentar y publicar en GitHub

Sábado/Domingo:
- 3h/día: Avanzar más o descansar
```

---

## 🎨 TIPS PARA DIBUJAR CONCEPTOS

### Elementos Visuales Recomendados:

**Datos:**
- 🔵 Círculos para escalares
- 📦 Rectángulos para vectores
- 🏢 Matrices como grids
- 🎯 Flechas para flujo de datos

**Operaciones:**
- ➕ Símbolos matemáticos
- 🔄 Flechas circulares para loops
- ⚡ Rayos para activaciones
- 🎲 Dados para aleatoriedad

**Modelos:**
- 🧠 Cerebro para neural networks
- 🌳 Árbol para decision trees
- 📊 Gráficas para visualizaciones
- 🎭 Máscaras para attention

**Colores:**
- 🔴 Rojo: Errores, loss
- 🟢 Verde: Aciertos, accuracy
- 🔵 Azul: Datos de entrada
- 🟡 Amarillo: Predicciones
- ⚪ Negro: Pesos, parámetros

---

## ✅ CHECKLIST SEMANAL

**Al final de cada semana, verifica:**
- [ ] He dibujado todos los conceptos estudiados
- [ ] Puedo explicar cada concepto en voz alta
- [ ] He implementado los ejercicios prácticos
- [ ] Entiendo las matemáticas detrás del código
- [ ] He visualizado los resultados
- [ ] He actualizado context_ia.md
- [ ] He hecho commit de mi código

---

## 🎯 PRÓXIMO PASO

**Estado actual:** Listo para empezar  
**Primer concepto a estudiar:** **Vector y Escalar** (Concepto #1)  
**Primer ejercicio práctico:** **NumPy Array Basics** (Ejercicio #1)

---

## 📚 RECURSOS COMPLEMENTARIOS

### Para Teoría Visual:
- **3Blue1Brown** (YouTube) - Visualizaciones matemáticas
- **StatQuest** (YouTube) - Estadística y ML explicado simple
- **Distill.pub** - Artículos interactivos de ML

### Para Práctica:
- **Kaggle Learn** - Cursos prácticos
- **Fast.ai** - Deep learning práctico
- **Papers with Code** - Implementaciones SOTA

### Para Matemáticas:
- **Khan Academy** - Cálculo y álgebra lineal
- **MIT OpenCourseWare** - Linear Algebra (Gilbert Strang)
- **Essence of Linear Algebra** (3Blue1Brown)

---

*Este archivo se actualiza conforme avanzas en tu aprendizaje. Marca ✅ cada concepto que domines.*