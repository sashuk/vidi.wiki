### Layer names notation

`[LAYER_TYPE:]SCHEMA_NAME.TABLE_NAME` (`mvt:exampleschema.exampletable`)

`LAYER_TYPE` defines the type of currently displayed layer. It can have values `t` (tile layer), `v` (vector layer), `mvt` (vector tile layer), `w` for WebGL layers. Empty `LAYER_TYPE` has the same value as the `t` value. 

Data is stored in the table `TABLE_NAME` in the database scheme `SCHEMA_NAME`. Depending on `meta` layer settings data can have a different representation, specified by`LAYER_TYPE`.


### Application initialization workflow

[https://github.com/sashuk/vidi/issues/142](https://github.com/sashuk/vidi/issues/142)

![](https://user-images.githubusercontent.com/1390758/45530823-1cb63400-b81f-11e8-8494-ddab80401be2.png)