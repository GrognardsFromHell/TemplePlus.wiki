To create a new Python property (or function), you need to insert a new entry inside the function `pyObjHandleType_getAttrNew`. 

`name` is the attribute name which the python looks up. Example: <br>
`obj.map` will run this function (`pyObjHandleType_getAttrNew`) with input `name = 'map'`.<br>
It is then up to you to do whatever you want with that - you can return a value, or you can return a method (function).

To create new python methods, you need to add an entry to the struct

`static PyMethodDef pyObjHandleMethods_New`

And then you should use the function `Py_FindMethod` to retrieve and return the message. See various examples inside the file `python.cpp`.