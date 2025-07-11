
## Inicializar el proyecto:
```
go mod init github.com/Calevin/go_htmx_crud
```

## Agregar dependencia chi
```
go get -u github.com/go-chi/chi/v5
```

Hola mundo
```go
	// Instancia del router Chi
	r := chi.NewRouter()

	// Middleware que loguea las peticiones en la consola
	r.Use(middleware.Logger)

	// Ruta GET
	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		// String "hola mundo" como respuesta
		_, err := w.Write([]byte("hola mundo"))
		if err != nil {
			log.Printf("Error escribiendo la respuesta: %v", err)
		}
	})

	// Se inicia el servidor en el puerto 3000
	log.Println("Servidor iniciado en http://localhost:3000")
	err := http.ListenAndServe(":3000", r)
	if err != nil {
		log.Fatalf("Error al iniciar el servidor: %v", err)
	}
```

## Agregar dependencia sqlite
```
go get github.com/mattn/go-sqlite3
```
Uso basico
```go
	// Abre la conexión con la base de datos. Si el archivo no existe, lo crea.
	db, err := sql.Open("sqlite3", filepath)
	if err != nil {
		log.Fatalf("Error abriendo la base de datos: %v", err)
	}

	// Ping confirma que la conexión es válida.
	if err = db.Ping(); err != nil {
		log.Fatalf("Error conectando a la base de datos: %v", err)
	}

	log.Println("Conexión a la base de datos SQLite exitosa.")

	createTagsTableSQL := `
	CREATE TABLE IF NOT EXISTS tags (
		"id"    INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
		"nombre" TEXT NOT NULL UNIQUE,
		"color"  TEXT
	);`

	statement, err := db.Prepare(createTagsTableSQL)
	if err != nil {
		log.Fatalf("Error preparando la query de creación de tabla: %v", err)
	}
	_, err = statement.Exec()
	if err != nil {
		log.Fatalf("Error ejecutando la query de creación de tabla: %v", err)
	}

	return db
```

## Instalar sqlc
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```
Crear archivos ```schema y query```
```
mkdir -p sql/schema sql/queries
touch sql/schema/schema.sql
touch sql/queries/query.sql
```

Creación archivo sqlc.yaml. Este archivo le dice a sqlc dónde encontrar los archivos SQL y dónde colocar el código Go generado.
```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: "sqlite"
    # Directorio con los archivos .sql que definen el esquema
    schema: "sql/schema"
    # Directorio con los archivos .sql que contienen las consultas
    queries: "sql/queries"
    gen:
      go:
        # Paquete Go que se generará
        package: "db"
        # Directorio de salida para el código Go
        out: "internal/db"
        # Habilita la generación de la interfaz Queries, útil para mocks
        emit_interface: true
        # Genera los struct tags para JSON, útil para APIs
        emit_json_tags: true
```

Ejemplo schema.sql
```sql
-- sql/schema/schema.sql

CREATE TABLE IF NOT EXISTS tags (
    "id"    INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "nombre" TEXT NOT NULL UNIQUE,
    "color"  TEXT
);

CREATE TABLE IF NOT EXISTS notes (
    "id"        INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "nombre"    TEXT NOT NULL,
    "contenido" TEXT
);

CREATE TABLE IF NOT EXISTS note_tags (
    "note_id" INTEGER NOT NULL,
    "tag_id"  INTEGER NOT NULL,
    PRIMARY KEY(note_id, tag_id),
    FOREIGN KEY(note_id) REFERENCES notes(id) ON DELETE CASCADE,
    FOREIGN KEY(tag_id) REFERENCES tags(id) ON DELETE CASCADE
);
```

Ejemplo query.sql
```sql
-- sql/queries/query.sql

-- name: CreateTag :one
INSERT INTO tags (nombre, color)
VALUES (?, ?)
RETURNING *;

-- name: GetTag :one
SELECT * FROM tags
WHERE id = ? LIMIT 1;

-- name: ListTags :many
SELECT * FROM tags
ORDER BY nombre;

-- name: CreateNote :one
INSERT INTO notes (nombre, contenido)
VALUES (?, ?)
RETURNING *;

-- name: ListNotes :many
SELECT * FROM notes
ORDER BY id DESC;

-- name: GetNote :one
SELECT * FROM notes
WHERE id = ? LIMIT 1;

-- name: UpdateNote :exec
UPDATE notes
SET nombre = ?, contenido = ?
WHERE id = ?;

-- name: DeleteNote :exec
DELETE FROM notes
WHERE id = ?;

-- name: LinkTagToNote :exec
INSERT INTO note_tags (note_id, tag_id)
VALUES (?, ?);

-- name: GetTagsForNote :many
SELECT t.* FROM tags t
JOIN note_tags nt ON t.id = nt.tag_id
WHERE nt.note_id = ?;
```

Explicación de la sintaxis de sqlc:

* ```-- name: CreateTag :one```: Define una función llamada ```CreateTag```. El comando ```:one``` le dice a ```sqlc``` que espera una única fila como resultado.
* ```:many```: Espera múltiples filas como resultado (generará un slice).
* ```:exec```: La consulta no devuelve filas (por ejemplo, UPDATE o DELETE).
* ```RETURNING *```: Es una sintaxis de SQL (soportada por SQLite y Postgres) que devuelve la fila que se acaba de insertar.

Ejecutar generador
```
sqlc generate
```
si no se instalo global:
```
~/go/bin/sqlc generate
``` 

En la carpeta ```internal/db``` se generan los archivos ```db.go  models.go  querier.go  query.sql.go```
* ```internal/db/db.go```: Contiene la interfaz Querier y el struct Queries.
* ```internal/db/models.go```: ¡Contiene los structs Note y Tag generados a partir del esquema (Ya puedes eliminar el archivo internal/models/models.go que se creo manualmente)
* ```internal/db/query.sql.go```: Contiene la implementación de cada consulta que se definió, con código Go seguro y tipado.

