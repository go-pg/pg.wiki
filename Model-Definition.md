Models are defined using Go structs which are mapped to PostgreSQL tables. Exported struct fields are mapped to table columns, unexported fields are ignored.

Table name and alias are automatically derived from the struct name by underscoring it. Table name is also pluralized, e.g. struct `Genre` gets table name `genres` and alias `genre`. Default table name can be overrided using `tableName` field. You can also override default function that pluralizes struct name via:

```go
func init() {
	orm.SetTableNameInflector(func(s string) string {
		return "myprefix_" + s
	})
}
```

Column name is derived from the struct field name by underscoring it, e.g. struct field `ParentId` gets column name `parent_id`. Default column name can be overridden using `sql` tag. Order of struct fields does not matter with the only exception being primary keys that must be defined before any other fields. Otherwise table relationships can be recognized incorrectly.

Column type is derived from Go struct field type, e.g. Go `string` is mapped to PostgreSQL `text`. Default column type can be overriden with `sql:"type:varchar(255)"` tag.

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

Please *note* that most struct tags in the following example have the same values as the defaults and are included only for demonstration purposes.

```go
type Genre struct {
	// tableName is an optional field that specifies custom table name and alias.
	// By default go-pg generates table name and alias from struct name.
	tableName struct{} `sql:"genres,alias:genre"` // default values are the same

	Id     int // Id is automatically detected as primary key
	Name   string
	Rating int `sql:"-"` // - is used to ignore field

	Books []Book `pg:"many2many:book_genres"` // many to many relation

	ParentId  int
	Subgenres []Genre `pg:"fk:parent_"` // fk specifies prefix for foreign key (parent_id)
}

func (g Genre) String() string {
	return fmt.Sprintf("Genre<Id=%d Name=%q>", g.Id, g.Name)
}

type Image struct {
	Id   int
	Path string
}

type Author struct {
	ID    int     // both "Id" and "ID" are detected as primary key
	Name  string  `sql:",unique"`
	Books []*Book // has many relation

	AvatarId int
	Avatar   Image
}

func (a Author) String() string {
	return fmt.Sprintf("Author<ID=%d Name=%q>", a.ID, a.Name)
}

type BookGenre struct {
	tableName struct{} `sql:"alias:bg"` // custom table alias

	BookId  int `sql:",pk"` // pk tag is used to mark field as primary key
	Book    *Book
	GenreId int `sql:",pk"`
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
	CreatedAt time.Time `sql:"default:now()"`
	UpdatedAt time.Time

	Genres       []Genre       `pg:"many2many:book_genres"` // many to many relation
	Translations []Translation // has many relation
	Comments     []Comment     `pg:"polymorphic:trackable_"` // has many polymorphic relation
}

func (b Book) String() string {
	return fmt.Sprintf("Book<Id=%d Title=%q>", b.Id, b.Title)
}

func (b *Book) BeforeInsert(db orm.DB) error {
	if b.CreatedAt.IsZero() {
		b.CreatedAt = time.Now()
	}
	return nil
}

// BookWithCommentCount is like Book model, but has additional CommentCount
// field that is used to select data into it. The use of `pg:",override"` tag
// is essential here and it overrides internal model properties such as table name.
type BookWithCommentCount struct {
	Book `pg:",override"`

	CommentCount int
}

type Translation struct {
	tableName struct{} `sql:",alias:tr"` // custom table alias

	Id     int
	BookId int    `sql:"unique:book_id_lang"`
	Book   *Book  // has one relation
	Lang   string `sql:"unique:book_id_lang"`

	Comments []Comment `pg:",polymorphic:trackable_"` // has many polymorphic relation
}

type Comment struct {
	TrackableId   int    // Book.Id or Translation.Id
	TrackableType string // "Book" or "Translation"
	Text          string
}
```