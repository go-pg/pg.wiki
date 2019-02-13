*Note*: starting from v8 all hooks accept `context.Context` as the first argument.

Models support optional hooks that accept `orm.DB` interface which value can be either `*pg.DB` or `*pg.Tx`.

```go
// AfterQuery is called after the model is loaded from database.
func (b *Book) AfterQuery(c context.Context, db orm.DB) error {
    return updateBookCache(b)
}

// BeforeSelectQuery is called before Select query is executed.
func (*Book) BeforeSelectQuery(c context.Context, db orm.DB, q *orm.Query) (*orm.Query, error) {
    q = q.Where("?TableAlias.deleted_at IS NULL")
    return q, nil
}

// AfterSelect is called after the model and all its relations (e.g. has one)
// are loaded from database.
func (b *Book) AfterSelect(c context.Context, db orm.DB) error {
    return updateBookCache(b)
}

func (b *Book) BeforeInsert(c context.Context, db orm.DB) error {
    if b.CreatedAt.IsZero() {
        b.CreatedAt = time.Now()
    }
    return nil
}

func (b *Book) AfterInsert(c context.Context, db orm.DB) error {
    return updateBookCache(b)
}

func (b *Book) BeforeUpdate(c context.Context, db orm.DB) error {
   return nil
}

func (b *Book) AfterUpdate(c context.Context, db orm.DB) error {
   return nil
}

func (b *Book) BeforeDelete(c context.Context, db orm.DB) error {
   return nil
}

func (b *Book) AfterDelete(c context.Context, db orm.DB) error {
   return nil
}
```