**Librerias utilizadas**

_squareup.picasso.Picasso_

Librería utilizada para mostrar las imágenes según URL.
La siguiente función es la utilizada

`Picasso.get().load([URL]).into([ObjImage])`


_google.gson.Gson_

Librería utilizada para poder pasar el documento Json a objeto.
La única dificultad es la que el objeto debe tener la misma estructura que el Json.

En el caso del proyecto, se ha utilizado la anotación `@SerializedName([Text])` para indicar en que propiedad del objeto iba cada campo.
La siguiente función es la utilizada

`Gson().fromJson([fileJson], [ObjectName]::class.java)`