# Database format

Todos los valores se serializan/deserializan en binario utilizando la librería Cereal (http://uscilab.github.io/cereal/)

## Key -> Value

* “Usuarios” -> Lista de ids de usuarios (std::vector<std::string>)

* “Usuario.xxx”  -> Usuario con id=xxx (class Usuario)

* “Conversation.xxx.yyy” -> Conversacion entre usuarios “xxx”, “yyy” (class Conversation)
