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

func (*Book) AfterScan(ctx context.Context) (context.Context, error) {
    return ctx, nil
}

func (b *Book) AfterSelect(ctx context.Context) (context.Context, error) {
    return ctx, nil
}

func (b *Book) BeforeInsert(ctx context.Context) (context.Context, error) {
    return ctx, nil
}

func (b *Book) AfterInsert(ctx context.Context) (context.Context, error) {
    return ctx, updateBookCache(b)
}

func (b *Book) BeforeUpdate(ctx context.Context) (context.Context, error) {
   return ctx, nil
}

func (b *Book) AfterUpdate(c context.Context) (context.Context, error) {
   return c, nil
}

func (b *Book) BeforeDelete(ctx context.Context) (context.Context, error) {
   return ctx, nil
}

func (b *Book) AfterDelete(ctx context.Context) (context.Context, error) {
   return ctx, nil
}
```