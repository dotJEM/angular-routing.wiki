Alternatively to updating views instantly, views can be updated within a transaction.

This is done by calling the `beginUpdate`,

```javascript
var t = $view.beginUpdate();
t.clear();
t.setOrUpdate('root', 'root.html');
t.setOrUpdate('hint', 'hint.html');
t.commit();
```