Models support optional hooks that are called before and after select, insert, update, and delete queries. Hook is called separately for each model.

```go
type Book struct{}

var _ orm.AfterScanHook = (*Book)(nil)
var _ orm.AfterSelectHook = (*Book)(nil)
var _ orm.BeforeInsertHook = (*Book)(nil)
var _ orm.AfterInsertHook = (*Book)(nil)
var _ orm.BeforeUpdateHook = (*Book)(nil)
var _ orm.AfterUpdateHook = (*Book)(nil)
var _ orm.BeforeDeleteHook = (*Book)(nil)
var _ orm.AfterDeleteHook = (*Book)(nil)

func (*Book) AfterScan(c context.Context) (context.Context, error) {
    return c, nil
}

func (b *Book) AfterSelect(c context.Context) (context.Context, error) {
    return c, nil
}

func (b *Book) BeforeInsert(c context.Context) (context.Context, error) {
    return c, nil
}

func (b *Book) AfterInsert(context.Context) (context.Context, error) {
    return c, updateBookCache(b)
}

func (b *Book) BeforeUpdate(c context.Context) (context.Context, error) {
   return c, nil
}

func (b *Book) AfterUpdate(c context.Context) (context.Context, error) {
   return c, nil
}

func (b *Book) BeforeDelete(c context.Context) (context.Context, error) {
   return c, nil
}

func (b *Book) AfterDelete(c context.Context) (context.Context, error) {
   return c, nil
}
```