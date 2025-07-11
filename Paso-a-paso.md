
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