Models support optional hooks that are called before and after select, insert, update, and delete queries.

```go
type Book struct{}

var _ orm.BeforeSelectHook = (*Book)(nil)
var _ orm.AfterSelectHook = (*Book)(nil)
var _ orm.BeforeInsertHook = (*Book)(nil)
var _ orm.AfterInsertHook = (*Book)(nil)
var _ orm.BeforeUpdateHook = (*Book)(nil)
var _ orm.AfterUpdateHook = (*Book)(nil)
var _ orm.BeforeDeleteHook = (*Book)(nil)
var _ orm.AfterDeleteHook = (*Book)(nil)

// BeforeSelect is called before Select query is executed.
func (*Book) BeforeSelectQuery(q *orm.Query) (*orm.Query, error) {
    q = q.Where("?TableAlias.deleted_at IS NULL")
    return q, nil
}

// AfterSelect is called after the model and all its relations (e.g. has one)
// are loaded from database.
func (b *Book) AfterSelect(q *orm.Query) (*orm.Query, error) {
    return q, updateBookCache(b)
}

func (b *Book) BeforeInsert(q *orm.Query) (*orm.Query, error) {
    if b.CreatedAt.IsZero() {
        b.CreatedAt = time.Now()
    }
    return q, nil
}

func (b *Book) AfterInsert(q *orm.Query) (*orm.Query, error) {
    return q, updateBookCache(b)
}

func (b *Book) BeforeUpdate(q *orm.Query) (*orm.Query, error) {
   return q, nil
}

func (b *Book) AfterUpdate(q *orm.Query) (*orm.Query, error) {
   return q, nil
}

func (b *Book) BeforeDelete(q *orm.Query) (*orm.Query, error) {
   return q, nil
}

func (b *Book) AfterDelete(q *orm.Query) (*orm.Query, error) {
   return q, nil
}
```