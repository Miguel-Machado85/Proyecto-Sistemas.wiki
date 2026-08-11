# Objetivo del producto

## Product Goal

Desarrollar un agente inteligente que facilite a los habitantes del municipio de Marinilla y funcionarios de la alcaldía el acceso sencillo y eficiente a la información disponible en el sistema de normativas SIGEM, brindando una experiencia inclusiva para todo tipo de usuarios, independientemente de su nivel de conocimiento tecnológico.

## Problema validado

El municipio de Marinilla cuenta con SIGEM, un repositorio (PDF e imágenes) con información sobre legislación, procesos y formatos de documentos. Hoy este repositorio:

1. No es accesible de forma sencilla para el ciudadano común.
2. No es utilizable por personas que no leen o escriben, ni por quienes no entienden el lenguaje jurídico del contenido.
3. Requiere actualización constante, especialmente en lo normativo, y no existe una forma fácil de mantenerlo ni de que la fuente de respuestas se actualice junto con él.

## Qué construiremos

Un agente conversacional tipo RAG (Retrieval-Augmented Generation) que aprende exclusivamente del contenido de SIGEM y permite que un ciudadano o funcionario:

- Pregunte por texto o por voz.
- Reciba respuestas adaptadas a su nivel de comprensión (caracterización de usuario).
- Obtenga explicación de procesos, entrega de formatos oficiales, y explicación de normatividad en lenguaje comprensible.

Y que un administrador pueda:

- Actualizar fácilmente los contenidos del repositorio SIGEM.
- Hacer que el agente "aprenda" automáticamente de esas actualizaciones (reindexación).

## Alineación estratégica

El valor a demostrar es: reducir la barrera de acceso a la información pública de la alcaldía (procesos, formatos, normatividad), sin exigirle al ciudadano que sepa leer, escribir o interpretar lenguaje jurídico — y mantener esa información viva sin depender de que un desarrollador reentrene el sistema manualmente cada vez que SIGEM cambia.