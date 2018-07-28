## ブラウザのデフォルト403画面が表示される
```python
from django.http import HttpResponseForbidden

return HttpResponseForbidden()
```


## カスタム403.htmlが使用できる

```python
from django.core.exceptions import PermissionDenied

raise PermissionDenied
```

