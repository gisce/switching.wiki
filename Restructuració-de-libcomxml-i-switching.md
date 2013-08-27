La idea és només utilitzar la llibreria switching i que la switching depengui de libComXML per gnerar els fitxers.

Jo ho separaria com a:

**switching.in** i **switching.out** quedant:

* `switching.in`
  * `switching.in.messages`
  * `switching.in.data`
  * `switching.in.types`
* `switching.out`
  * `switching.out.messages`