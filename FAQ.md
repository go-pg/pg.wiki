Moved to https://pg.uptrace.dev/faq.html

### How to check connection health?

```go
_, err := db.Exec("SELECT 1")
if err != nil {
	fmt.Println("PostgreSQL is down")
}
```

### How to insert zero/false value?

All Go zero values (zero, empty string, `false`, and `nil`) are marshaled as SQL `DEFAULT` which typically is stored as `NULL`. If you want to insert zero values as is please use `pg:",use_zero"` tag on the field.

``` go
type Item struct {
	Available bool `pg:",use_zero"`
}
```

### How to view queries this library generates?

You can setup query logger like this:

```go
type dbLogger struct { }

func (d dbLogger) BeforeQuery(c context.Context, q *pg.QueryEvent) (context.Context, error) {
	return c, nil
}

func (d dbLogger) AfterQuery(c context.Context, q *pg.QueryEvent) error {
	fmt.Println(q.FormattedQuery())
	return nil
}

db := pg.Connect(&pg.Options{...})
db.AddQueryHook(dbLogger{})
```

Or you can configure PostgreSQL to log every query by adding following lines to your postgresql.conf (usually /etc/postgresql/9.5/main/postgresql.conf):

```
log_statement = 'all'
log_min_duration_statement = 0
```

Then just tail the log file:

```shell
tail -f /var/log/postgresql/postgresql-9.5-main.log
```

### How to connect to Google Cloud SQL using proxy?

```go
import "github.com/GoogleCloudPlatform/cloudsql-proxy/proxy/proxy"

db := pg.Connect(&pg.Options{
    Dialer: func(network, addr string) (net.Conn, error) {
        return proxy.Dial("project-name:region:instance-name")
    },
})
```

### How to connect to Google Cloud SQL from App Engine (standard environment)?

```go
// +build appengine

package myapp

import (
	"net"
	"os"

	"github.com/go-pg/pg"
	"google.golang.org/appengine"
	"google.golang.org/appengine/cloudsql"
)

func NewDB() *pg.DB {
	// Connect to local instance in development
	// Environment variables can be set via app.yaml
	if appengine.IsDevAppServer() {
		return pg.Connect(&pg.Options{
			Addr:     os.Getenv("LOCALSQL_HOST")+":"+os.Getenv("LOCALSQL_PORT"),
			User:     os.Getenv("LOCALSQL_USER"),
			Password: os.Getenv("LOCALSQL_PASS"),
			Database: os.Getenv("LOCALSQL_NAME"),
		})
	}

	// Connect to Cloud SQL in production
	// Environment variables can be set via app.yaml
	return pg.Connect(&pg.Options{
		Dialer: func(network, addr string) (net.Conn, error) {
			return cloudsql.Dial(os.Getenv("CLOUDSQL_HOST")) // project-name:region:instance-name
		},
		User:     os.Getenv("CLOUDSQL_USER"),
		Password: os.Getenv("CLOUDSQL_PASS"),
		Database: os.Getenv("CLOUDSQL_NAME"),
	})
}
```

### How to get last inserted id?

`LastInsertId` is a concept from MySQL world - PostgreSQL does not support it. Instead you should use `RETURNING` as described in details at [StackOverflow](https://stackoverflow.com/questions/2944297/postgresql-function-for-last-inserted-id):

```go
_, err := tx.QueryOne(record, "INSERT INTO test_table (x) VALUES ('x') RETURNING id", record)
```

or using ORM:

```
_, err := db.Model(&record).Returning("id").Update()
```

go-pg automatically scans the returned data into the model just like with `SELECT id` query. `DB.Insert` should automatically add `Returning` for you.

### Why go-pg?

- No `rows.Close` to manually manage connections.
- go-pg automatically maps rows on Go structs and slice.
- go-pg is 2x-10x faster than GORM on querying 100 rows from table.

    ```
    BenchmarkQueryRowsGopgOptimized-4          	   10000	    122138 ns/op	   83472 B/op	     625 allocs/op
    BenchmarkQueryRowsGopgReflect-4            	   10000	    137208 ns/op	   87488 B/op	     736 allocs/op
    BenchmarkQueryRowsGopgORM-4                	   10000	    142029 ns/op	   87920 B/op	     741 allocs/op
    BenchmarkQueryRowsStdlibPq-4               	   10000	    162664 ns/op	  161631 B/op	    1324 allocs/op
    BenchmarkQueryRowsGORM-4                   	    2000	    569147 ns/op	  415272 B/op	    6966 allocs/op
    ```

- go-pg generates much more effecient queries for joins.

    ##### Has one relation

    ```
    BenchmarkModelHasOneGopg-4                 	    5000	    273181 ns/op	   62692 B/op	    1080 allocs/op
    BenchmarkModelHasOneGORM-4                 	     500	   3320562 ns/op	 1528489 B/op	   71630 allocs/op
    ```

    go-pg:

    ```go
    db.Model(&books).Column("book.*").Relation("Author").Limit(100).Select()
    ```

    ```sql
    SELECT "book".*, "author"."id" AS "author__id", "author"."name" AS "author__name"
    FROM "books" AS "book"
    LEFT JOIN "authors" AS "author" ON "author"."id" = "book"."author_id"
    LIMIT 100
    ```

    GORM:

    ```go
    db.Preload("Author").Limit(100).Find(&books).Error
    ```

    ```sql
    SELECT  * FROM "books"   LIMIT 100
    SELECT  * FROM "authors"  WHERE ("id" IN ('1','2'...'100'))
    ```

    ##### Has many relation

    ```
    BenchmarkModelHasManyGopg-4                	     500	   2825899 ns/op	  311556 B/op	    5501 allocs/op
    BenchmarkModelHasManyGORM-4                	     200	   7538012 ns/op	 3333023 B/op	   71756 allocs/op
    ```

    go-pg:

    ```go
    db.Model(&books).Column("book.*").Relation("Translations").Limit(100).Select()
    ```

    ```sql
    SELECT "book".* FROM "books" AS "book" LIMIT 100
    SELECT "translation".* FROM "translations" AS "translation"
    WHERE ("translation"."book_id") IN ((100), (101), ... (199));
    ```

    GORM:

    ```go
    db.Preload("Translations").Limit(100).Find(&books).Error
    ```

    ```sql
    SELECT * FROM "books" LIMIT 100;
    SELECT * FROM "translations"
    WHERE ("book_id" IN (1, 2, ..., 100));
    SELECT * FROM "authors" WHERE ("book_id" IN (1, 2, ..., 100));
    ```

   ##### Many to many relation

    ```
    BenchmarkModelHasMany2ManyGopg-4           	     500	   3184262 ns/op	  397883 B/op	    7523 allocs/op
    BenchmarkModelHasMany2ManyGORM-4           	     200	   8233222 ns/op	 3686341 B/op	   77236 allocs/op
    ```

    go-pg:

    ```go
    db.Model(&books).Column("book.*").Relation("Genres").Limit(100).Select()
    ```

    ```sql
    SELECT "book"."id" FROM "books" AS "book" LIMIT 100;
    SELECT * FROM "genres" AS "genre"
    JOIN "book_genres" AS "book_genre" ON ("book_genre"."book_id") IN ((1), (2), ..., (100))
    WHERE "genre"."id" = "book_genre"."genre_id";
    ```

    GORM:

    ```go
    db.Preload("Genres").Limit(100).Find(&books).Error
    ```

    ```sql
    SELECT * FROM "books" LIMIT 100;
    SELECT * FROM "genres"
    INNER JOIN "book_genres" ON "book_genres"."genre_id" = "genres"."id"
    WHERE ("book_genres"."book_id" IN ((1), (2), ..., (100)));
    ```