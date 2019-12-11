go-pg requires Go version with [Modules](https://github.com/golang/go/wiki/Modules) support and uses import versioning:

``` shell
go mod init github.com/my/repo
go get github.com/go-pg/pg/v9
```

* [Model definition](https://github.com/go-pg/pg/wiki/Model-Definition)
* [Model hooks](https://github.com/go-pg/pg/wiki/Model-Hooks)
* [Writing queries](https://github.com/go-pg/pg/wiki/Writing-Queries)
  * [Placeholders](https://github.com/go-pg/pg/wiki/Writing-Queries#placeholders)
  * [Select](https://github.com/go-pg/pg/wiki/Writing-Queries#select)
  * [CTE and subqueries](https://github.com/go-pg/pg/wiki/Writing-Queries#cte-and-subqueries)
  * [Column names](https://github.com/go-pg/pg/wiki/Writing-Queries#column-names)
  * [Pagination](https://github.com/go-pg/pg/wiki/Writing-Queries#pagination)
  * [Insert](https://github.com/go-pg/pg/wiki/Writing-Queries#insert)
  * [Update](https://github.com/go-pg/pg/wiki/Writing-Queries#update)
  * [Delete](https://github.com/go-pg/pg/wiki/Writing-Queries#delete)
  * [Has one](https://github.com/go-pg/pg/wiki/Writing-Queries#has-one)
  * [Belongs to](https://github.com/go-pg/pg/wiki/Writing-Queries#belongs-to)
  * [Has many](https://github.com/go-pg/pg/wiki/Writing-Queries#has-many)
  * [Has many to many](https://github.com/go-pg/pg/wiki/Writing-Queries#has-many-to-many)
  * [Executing custom queries](https://github.com/go-pg/pg/wiki/Writing-Queries#executing-custom-queries)
* [FAQ](https://github.com/go-pg/pg/wiki/FAQ)
  * [How to check connection health?](https://github.com/go-pg/pg/wiki/FAQ#how-to-check-connection-health)
  * [How can I view/log queries this library generates?](https://github.com/go-pg/pg/wiki/FAQ#how-can-i-viewlog-queries-this-library-generates)
  * [How to connect to Google SQL using proxy?](https://github.com/go-pg/pg/wiki/FAQ#how-to-connect-to-google-sql-using-proxy)
  * [Why go-pg?](https://github.com/go-pg/pg/wiki/FAQ#why-go-pg)