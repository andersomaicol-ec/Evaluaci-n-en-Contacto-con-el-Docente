# Sistema de Servicios Web en Go (JSON API)

**Fecha:** Diciembre 2026  
**Integrantes del grupo:** [Nombre 1], [Nombre 2], [Nombre 3]  
**Entorno de desarrollo:** Go 1.22+ e IntelliJ IDEA  

## Objetivo del programa
Implementar un conjunto de al menos ocho servicios web RESTful en Go con serialización y deserialización JSON, aplicando buenas prácticas de arquitectura, manejo de estados HTTP y diseño de APIs escalables.

## Principales funcionalidades del código
1. **Estado del servicio (`GET /api/health`)**: Verifica disponibilidad y versión del API.
2. **Catálogo de ítems (`GET /api/items`)**: Lista recursos disponibles en formato JSON.
3. **Consulta individual (`GET /api/items/{id}`)**: Obtiene un recurso específico o devuelve `404`.
4. **Creación de recurso (`POST /api/items`)**: Recibe JSON, valida campos y registra un nuevo elemento (`201`).
5. **Actualización de recurso (`PUT /api/items/{id}`)**: Modifica un recurso existente.
6. **Eliminación de recurso (`DELETE /api/items/{id}`)**: Remueve un recurso por ID.
7. **Búsqueda y filtrado (`GET /api/search?q=...`)**: Filtra registros según parámetros de consulta.
8. **Métricas y resumen (`GET /api/stats`)**: Calcula estadísticas agregadas del sistema.

## Cómo ejecutar en IntelliJ IDEA
1. Descomprime esta carpeta y ábrela en **IntelliJ IDEA** (`File > Open`).
2. Verifica que el SDK de Go esté configurado en `Settings > Go > GOROOT`.
3. Abre `cmd/server/main.go` y haz clic en el botón **Run** (`▶`).
4. Abre `requests.http` para probar los 8 servicios web directamente desde el IDE.
