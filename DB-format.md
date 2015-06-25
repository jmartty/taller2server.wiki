# Database format

Todos los valores se serializan/deserializan en binario utilizando la librería Cereal (http://uscilab.github.io/cereal/)

## Key -> Value

* “_Usuarios_” -> Lista de ids de usuarios (`std::vector<std::string>`)

* “_Usuario.xxx_”  -> Usuario con id=xxx (`class Usuario`)

* “_Conversation.xxx.yyy_” -> Conversacion entre usuarios con ids “xxx”, “yyy” (`class Conversacion`)

* “_Broadcast_”  -> Lista de mensajes de broadcast (`class Broadcast`)