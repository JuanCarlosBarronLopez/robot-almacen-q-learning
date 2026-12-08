# Navegación de un robot de almacén con Q-learning

Un robot aprende a llevar un paquete de la salida a la zona de entrega en una cuadrícula de 5 × 5. La política aprendida llega en **8 pasos** en el mapa original y en **14 pasos** en un segundo mapa. En ambos casos, la búsqueda en anchura confirma que la ruta es mínima.

**[Abrir en Google Colab](https://colab.research.google.com/github/JuanCarlosBarronLopez/robot-almacen-q-learning/blob/main/robot_almacen.ipynb)** · [Ver el notebook en GitHub](robot_almacen.ipynb)

![Dos cuadrículas muestran los recorridos de 8 y 14 pasos que evitan los estantes entre la salida y la entrega.](assets/rutas.png)

## Método y resultados

El entorno recompensa la entrega con +20, descuenta 1 por avanzar y penaliza los choques con −5. El agente aprende una tabla de valores Q mediante exploración ε-greedy. La evaluación final desactiva la exploración y compara la ruta resultante con el mínimo calculado mediante búsqueda en anchura.

| Prueba | Resultado |
| --- | --- |
| Agente aleatorio en el mapa original | 22 entregas en 100 intentos |
| Entrenamiento base en el mapa original | 499 entregas en 500 episodios |
| Política final en el mapa original | 8 pasos · recompensa +13 |
| Política final en el mapa rediseñado | 14 pasos · recompensa +7 |

![La media móvil de movimientos cae durante el entrenamiento y termina cerca del mínimo de ocho.](assets/curva-aprendizaje.png)

Con la semilla elegida, el promedio pasa de **38.65** a **8.80** movimientos entre los primeros y los últimos 20 episodios. El cuaderno también varía la exploración, el descuento y la tasa de aprendizaje por separado para comparar sus efectos.

## Reproducir

1. Abre el notebook en Colab y selecciona **Entorno de ejecución → Ejecutar todo**.
2. En el simulador final, elige un mapa, ajusta los parámetros y recorre la política aprendida paso a paso.

Para ejecutarlo en JupyterLab con Python 3.11, instala las [dependencias](requirements.txt) y abre el notebook. Los mapas se definen en Python y el proyecto funciona sin archivos de datos externos.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab robot_almacen.ipynb
```

Proyecto académico de **Juan Carlos Barrón López**.
