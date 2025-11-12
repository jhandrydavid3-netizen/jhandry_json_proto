## Análisis de Resultados
Completa esta tabla después de ejecutar npm test:

| Formato | Tamaño Promedio | Observaciones |
|----------|-----------------|----------------|
| JSON     | 66 bytes         | El formato es legible y fácil de interpretar, pero ocupa más espacio debido a los nombres de los campos y al formato de texto. |
| Protobuf | 35 bytes         | El mensaje se serializa en binario, lo que reduce el tamaño y mejora la velocidad de transmisión.

---

## Preguntas,
¿Cuál formato es más compacto? ¿Por cuánto?

Protobuf es más compacto, aproximadamente un 46.97% más pequeño que JSON.

,

¿Por qué Protobuf es más pequeño que JSON?

Porque utiliza codificación binaria en lugar de texto y define los campos mediante índices numéricos, reduciendo la cantidad de datos enviados.

,

,

¿Cuándo usarías JSON?

Cuando se necesita legibilidad humana o compatibilidad con aplicaciones web y APIs REST.

,

¿Cuándo usarías Protobuf?

Cuando se requiere mayor eficiencia, menor tamaño y velocidad de transmisión, como en sistemas distribuidos o comunicación entre microservicios.