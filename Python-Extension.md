To create a new Python property (or function), you need to insert a new entry inside the function `pyObjHandleType_getAttrNew`. `name` is the attribute name which the python looks up. Example: <br>
`obj.map` will run this function with input `name = map`.

To create new python functions, you need to add an entry to the struct

`static PyMethodDef pyObjHandleMethods_New`