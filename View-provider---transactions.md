Alternatively to updating views instantly, views can be updated within a transaction.

This is done by calling the `beginUpdate`,

```javascript
var t = $view.beginUpdate();
$view.clear();
$view.setOrUpdate('root', 'root.html');
$view.setOrUpdate('hint', 'hint.html');
t.commit();
```