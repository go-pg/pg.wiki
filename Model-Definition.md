Moved to https://pg.uptrace.dev/models.html

Models are defined using Go structs which are mapped to PostgreSQL tables. Exported struct fields are mapped to table columns, unexported fields are ignored. go-pg recognizes following struct fields tags:

| Tag                                            | Comment                                            |
| ---------------------------------------------- | -------------------------------------------------- |
| tableName struct{} \`pg:"table_name"\`         | Overrides default table name.                      |
| tableName struct{} \`pg:"alias:table_alias"\`  | Overrides default table alias name.                |
| tableName struct{} \`pg:"select:view_name"\`   | Specifies view name to be used for SELECT queries. |
| tableName struct{} \`pg:",discard_unknown_columns"\`                  | Ignore column if it's not defined on the table.    |
| pg:"-"                                         | Ignores the field.                                 |
| pg:"column_name"                               | Overrides default column name.                     |
| pg:"alias:alt_name"                            | Alternative column name.                           |
| pg:",pk"                                       | Primary key. Multiple primary keys are supported.  |
| pg:",nopk"                                     | Not a primary key.                                 |
| pg:"type:uuid"                                 | SQL type.                                          |
| pg:"default:gen_random_uuid()"                 | Default value for the column.                      |
| pg:",notnull"                                  | Adds `NOT NULL` SQL constraint.                    |
| pg:",unique"                                   | Causes `CreateTable` to create unique constraint.  |
| pg:",unique:group_name"                        | Same for a group of columns.                       |
| pg:"on_delete:RESTRICT"                        | Overrides `ON DELETE` clause for foreign keys.     |
| pg:",array"                                    | Enables PostgreSQL array support.                  |
| pg:",hstore"                                   | Enables PostgreSQL hstore support.                 |
| pg:"composite:type_name"                       | Enables PostgreSQL composite support.              |
| pg:",use_zero"                                 | Disables marshaling Go zero values as SQL `NULL`.  |
| pg:",json_use_number"                          | Uses `json.Decoder.UseNumber` to decode JSON.      |
| pg:"many2many:<join table name>"               | Adds a join expression.                            |
| DeletedAt time.Time \`pg:",soft_delete"\`      | Enables soft deletes supports.                     |

Table name and alias are automatically derived from the struct name by underscoring it. Table name is also pluralized, e.g. struct `Genre` gets table name `genres` and alias `genre`. Default table name and alias can be overrided using `tableName` field:

```go
type Genre struct {
	tableName struct{} `pg:"myprefix_genres,alias:g"`
}
```

You can also specify different table name for `SELECT` queries:

```go
type Genre struct {
	tableName struct{} `pg:"select:genres_view,alias:g"`
}
```

go-pg returns an error when it encounters unknown column which can be changed using `pg:",discard_unknown_columns"` tag on `tableName` struct field.

It is possible to override the function that pluralizes struct name.
For example, this will derive singular table names instead:

```go
func init() {
	orm.SetTableNameInflector(func(s string) string {
		return s
	})
}
```

Column name is derived from the struct field name by underscoring it, e.g. struct field `ParentId` gets column name `parent_id`. Default column name can be overridden using `pg` tag:

```go
type Genre struct {
    Id int `pg:"pk_id"`
}
```

Column type is derived from Go struct field type, e.g. Go `string` is mapped to PostgreSQL `text`. Default column type can be overriden with `pg:"type:varchar(255)"` tag.

| Go type               | PostgreSQL type  |
|-----------------------|------------------|
| int8, uint8, int16    | smallint         |
| uint16, int32         | integer          |
| uint32, int64, int    | bigint           |
| uint, uint64          | bigint           |
| float32               | real             |
| float64               | double precision |
| bool                  | boolean          |
| string                | text             |
| []byte                | bytea            |
| struct, map, array    | jsonb            |
| time.Time             | timestamptz      |
| net.IP                | inet             |
| net.IPNet             | cidr             |

In order to use PostgreSQL array you have to add `pg:",array"` [tag to the struct field](https://godoc.org/github.com/go-pg/pg#example-DB-Model-PostgresArrayStructTag) or use [pg.Array wrapper](https://godoc.org/github.com/go-pg/pg#example-Array).

In order to use PostgreSQL Hstore you have to add `pg:",hstore"` [tag to the struct field](https://godoc.org/github.com/go-pg/pg#example-DB-Model-HstoreStructTag) or use [pg.Hstore wrapper](https://godoc.org/github.com/go-pg/pg#example-Hstore).

By default all columns except primary keys are nullable and go-pg marshals Go zero values (empty string, 0, zero time, empty map or slice) as SQL `NULL`. This behavior can be changed using `pg:",use_zero"` tag.

Default value for a column can be specified on SQL level using `pg:"default:now()"` tag.

Please *note* that most struct tags in the following example have the same values as the defaults and are included only for demonstration purposes.

```go
type Genre struct {
	// tableName is an optional field that specifies custom table name and alias.
	// By default go-pg generates table name and alias from struct name.
	tableName struct{} `pg:"genres,alias:genre"` // default values are the same

	Id     int // Id is automatically detected as primary key
	Name   string
	Rating int `pg:"-"` // - is used to ignore field

	Books []Book `pg:"many2many:book_genres"` // many to many relation

	ParentId  int
	Subgenres []Genre `pg:"fk:parent_id"` // fk specifies foreign key
}

type Image struct {
	Id   int
	Path string
}

type Author struct {
	ID    int     // both "Id" and "ID" are detected as primary key
	Name  string  `pg:",unique"`
	Books []*Book // has many relation

	AvatarId int
	Avatar   Image
}

func (a Author) String() string {
	return fmt.Sprintf("Author<ID=%d Name=%q>", a.ID, a.Name)
}

type BookGenre struct {
	tableName struct{} `pg:"alias:bg"` // custom table alias

	BookId  int `pg:",pk"` // pk tag is used to mark field as primary key
	Book    *Book
	GenreId int `pg:",pk"`
	Genre   *Genre

	Genre_Rating int // belongs to and is copied to Genre model
}

type Book struct {
	Id        int
	Title     string
	AuthorID  int
	Author    Author // has one relation
	EditorID  int
	Editor    *Author   // has one relation
	CreatedAt time.Time `pg:"default:now()"`
	UpdatedAt time.Time

	Genres       []Genre       `pg:"many2many:book_genres"` // many to many relation
	Translations []Translation // has many relation
	Comments     []Comment     `pg:"polymorphic:trackable_"` // has many polymorphic relation
}

func (b *Book) BeforeInsert(db orm.DB) error {
	if b.CreatedAt.IsZero() {
		b.CreatedAt = time.Now()
	}
	return nil
}

// BookWithCommentCount is like Book model, but has additional CommentCount
// field that is used to select data into it. The use of `pg:",inherit"` tag
// is essential here and it is used to inherit internal model properties such as table name.
type BookWithCommentCount struct {
	Book `pg:",inherit"`

	CommentCount int
}

type Translation struct {
	tableName struct{} `pg:",alias:tr"` // custom table alias

	Id     int
	BookId int    `pg:"unique:book_id_lang"`
	Book   *Book  // has one relation
	Lang   string `pg:"unique:book_id_lang"`

	Comments []Comment `pg:",polymorphic:trackable_"` // has many polymorphic relation
}

type Comment struct {
	TrackableId   int    // Book.Id or Translation.Id
	TrackableType string // "Book" or "Translation"
	Text          string
}
```