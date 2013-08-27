La idea és només utilitzar la llibreria switching i que la switching depengui de [libComXML](https://github.com/gisce/libComXML) per gnerar els fitxers.

Jo ho separaria com a:

**switching.in** i **switching.out** quedant:

* `switching.in`
  * `switching.in.messages`
  * `switching.in.data`
  * `switching.in.types`
* `switching.out`
  * `switching.out.messages`
  * `switching.out.helpers`
  * `switching.out.funcions`

Els imports per l'exportació d'un F1

```python
from libcomxml.messages import facturacio as f1
from libcomxml.messages import mesures as m
from libcomxml.helpers.funcions import *
```

quedarien de la següent forma

```python
from switching.out.messages import facturacio as f1
from switching.out.messages import mesures as m
from switching.out.helpers.funcions import *
```