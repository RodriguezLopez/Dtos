# Dtos
📘 Teoría: DTOs Anidados y Validación Condicional

1️⃣ ¿Qué es un DTO?

Piensa en un DTO como una caja de regalo con instrucciones. 🎁

Dentro de la caja hay cosas (datos) que necesitamos.

Las instrucciones dicen qué tipo de cosas deben estar adentro y cómo deben lucir.

Por ejemplo: si la caja es un “DTO de usuario”, podría decir:

Debe tener un nombre que sea un texto.

Debe tener una edad que sea un número.

Si alguien mete algo que no sigue las instrucciones, la caja se rechaza.

2️⃣ DTOs Anidados

Ahora imagina que dentro de tu caja de regalo hay otra caja más pequeña. 📦➡️📦

Por ejemplo, tu “DTO de usuario” tiene dentro una “DTO de dirección”.

La caja de dirección también tiene instrucciones: debe tener calle, ciudad y código postal.

Esto es lo que significa DTO anidado: un DTO dentro de otro DTO, cada uno con sus propias reglas.

Analogía:

Tú eres un jugador de Minecraft. Tu inventario (DTO principal) tiene herramientas, comida y cofres.

Cada cofre (DTO anidado) también tiene sus propias reglas: solo puede tener bloques, no herramientas.

3️⃣ Validación Condicional

A veces no todas las instrucciones se aplican todo el tiempo. ⏳

Imagina que tu caja dice: “Si vas a enviar un regalo por correo, debes poner la dirección; si lo entregas en persona, no hace falta.”

Esa es la validación condicional: solo aplicas ciertas reglas si se cumple una condición.

Analogía:

Si el método de pago es tarjeta, necesitas el número de la tarjeta.

Si el método es efectivo, no necesitas número de tarjeta.

Es como decir: “Solo necesitas sombrero si vas a salir a la nieve.” ❄️🧢

4️⃣ Por qué es útil

Evita errores: No recibirás datos que no tengan sentido.

Organiza tu información: Sabes exactamente qué esperar en cada caja.

Hace todo más seguro: Nadie puede mandar cosas raras que rompan tu programa.

Reutilizable: Puedes usar la misma caja (DTO) en varias partes del programa.

Analogía final:
Piensa en un restaurante:

Cada pedido es un DTO.

El pedido puede tener un “combo” dentro, que es otro DTO (pizza + bebida).

Solo se pide salsa extra si el cliente lo quiere (validación condicional).

Esto mantiene todo ordenado, evita confusiones y hace que todos los pedidos lleguen correctos.
