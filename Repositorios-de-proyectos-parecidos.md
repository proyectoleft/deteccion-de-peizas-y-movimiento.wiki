1. ale93111/ajedrez frambuesa
•Enlace: https://github.com/ale93111/raspberry-chess
•Descripción: Usa una Raspberry Pi con YOLOv5n para detectar piezas pintadas en rojo/verde y cv2.findChessboardCornersSB() para detectar el tablero, con evaluación en tiempo real.
•Diferencias: 
o Usa piezas coloreadas específicamente para detección
o No valida reglas de ajedrez explícitamente como lo hará tu movimiento.py .
2. rondinellimorais/reconocimiento_de_ajedrez
•Enlace: https://github.com/rondinellimorais/chess_recognition
•Descripción: Detecta piezas con YOLOv4 y mapea el tablero a una matriz 8x8 para análisis con Minimax, ejecutado en una PC (no Raspberry Pi).
•Diferencias: 
o No está diseñado para Raspberry Pi, sino para PC.
o No tiene interfaz gráfica ni validación de movimientos en tiempo real como tu enfoque.
o Enfocado en análisis estratégico, no en mostrar movimientos en una interfaz.
3. ThanosM97/reconocimiento de ajedrez de extremo a extremo
•Enlace: https://github.com/ThanosM97/end-to-end-chess-recognition
•Descripción: Convierte imágenes de tableros a notación FEN usando redes neuronales profundas, con el conjunto de datos ChessReD de 10,800 imágenes.
•Diferencias: 
o No usa YOLO ni Raspberry Pi; se basa en CNN personalizados.
o No incluye detección en tiempo real ni interfaz gráfica.
o Tu proyecto añade validación de reglas, que este no aborda.

