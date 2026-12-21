---
created: 2026-12-19T14:40
updated: 2026-12-21T06:50
title: "Dos días con OpenIDEA: cuando un clon de software hecho con IA deja de parecer basura"
---
Hace un par de semanas vi noticias de que JetBrains —la empresa detrás de muchos de mis IDE favoritos— está recortando personal. Más o menos al mismo tiempo, circularon historias sobre clones gratuitos de Adobe publicados hace meses por un solo desarrollador usando IA. Mi primera reacción fue: «Bueno, la ofensiva de la IA contra las empresas de software parece seria, pero ¿qué tan legítima es en realidad?». Los críticos decían que esos clones eran apenas un 30 % funcionales en comparación con los originales. El 30 % probablemente cubre el uso diario de la mayoría de la gente en cualquier software, y solo eso ya basta para mermar el flujo de ingresos de una empresa seria; aun así, seguía sintiéndose más como una molestia que como un reemplazo existencial.

Esa comprensión cambió radicalmente hace dos días, cuando me topé con **OpenIDEA** por una recomendación aleatoria de YouTube.

## Realidad del hardware, RustRover y Zed

Si miras cómo he estado trabajando en Rust, la fricción ha sido evidente desde hace un tiempo. He estado dividido entre RustRover y Zed. RustRover es genuinamente bueno en concepto, pero simplemente no puede manejar un proyecto de un tamaño razonable. Quizá mi estación de trabajo es un poco vieja —una máquina de 2012—, pero sigue corriendo bien la mayoría de los juegos porque era hardware de gama alta cuando la compré, con 32 GB de RAM. En aquel entonces era un equipo monstruoso y _debería_ seguir ejecutando software serio sin drama. En su mayoría lo hace, justo hasta que te topas con RustRover.

Para mí, RustRover es un devorador enorme de recursos. Esperar que funcione con normalidad solo sirve en proyectos de juguete, quizá con menos de 10 archivos. En cuanto incorporas _crates_ dependientes que hacen trabajo real, como los _crates_ de `windows`, no se comporta como nadie esperaría. Por eso me pasé a Zed. Para ser honesto, Zed nunca me dio la sensación de poner la parte de IDE del trabajo en primer lugar. El equipo de Zed parece mucho más interesado en demostrar que GPUI es la próxima generación del desarrollo de GUI que en ofrecer una experiencia profunda de IDE. Para un ingeniero veterano, la curva de aprendizaje es horrible. Aun así, para mantener un IDE razonablemente funcional con vida dentro de mi entorno de trabajo, no tuve mucha opción más que adaptarme a su ideología de diseño sobresimplificada.

## Qué cambió en 48 horas

Instalar OpenIDEA cambió por completo la ecuación. Ni siquiera está en la 1.0 y _ya supera_ a JetBrains de formas difíciles de poner en palabras. Por lo que entiendo, este único IDE apunta a reemplazar toda la línea de productos de JetBrains específicos por lenguaje. Todavía no he hecho pruebas de estrés en todos los lenguajes, pero me imagino que darán una impresión parecida a la de Rust, lo cual es _sumamente satisfactorio_.

Un defecto grave del minimalismo de Zed es que carece de funciones básicas de refactorización. Para un lenguaje fuertemente tipado y estrictamente idiomático como Rust, la refactorización —incluso sin IA— debería ser innegociable. Mover un módulo debería ser pan comido, pero esos flujos de trabajo faltan en Zed. En OpenIDEA están todos ahí. No diría que ya está al 100 % de RustRover, pero fácilmente supera el 95 %, lo cual es más que suficiente. Peor —o mejor— es el rendimiento: da la sensación de que usa incluso menos RAM que Zed. ¿Cómo es posible algo así?

Solo llevo dos días usándolo, lo cual está lejos de ser suficiente para un veredicto final. Aun así, cero caídas y cerca del 99,9 % del comportamiento anunciado nada más sacarlo de la caja me hacen preocuparme en serio por el futuro de JetBrains —y, sinceramente, por todas las empresas de software construidas sobre una economía similar.

## Clones, «HuaLongAI» y otro tipo de palanca

Para mí es obvio que OpenIDEA no es el resultado de un trabajo creativo, sino meramente un clon hecho con IA. En su página principal de GitHub dice que está respaldado por una empresa de IA china, «HuaLongAI». Sin embargo, el nivel de sofisticación y estabilidad ya supera lo que habríamos llamado _AI-slop_. Quiero decir, simplemente no puedo llamarlo _slop_ en ningún sentido. En esta etapa temprana de desarrollo ya es una obra maestra.

Me recuerda que Trump siempre dice que «los chinos están robando nuestra propiedad intelectual» o algo por el estilo. Pero ¿los chinos realmente _roban_ algo? Quizá sea momento de reconsiderar esa postura. Tal vez sea la estrategia de los comunistas para atacar a Estados Unidos desde una perspectiva totalmente nueva. Es decir, en lugar de ofrecer productos baratos desde una fábrica en la ladera de una montaña, ahora distribuyen productos de software con un nivel de sofisticación que saca de plano a los originales del mercado.

¿No es eso algo que de verdad debería preocuparnos?

## Conclusión personal sobre el software IDE comercial

Dejando a un lado todas las preocupaciones de la industria y las perspectivas geopolíticas, desde mi punto de vista personal, algo egoísta, en realidad daría la bienvenida a la aparición de una herramienta tan poderosa. Antes tenía que usar distintas herramientas (aunque fueran del mismo proveedor) para abrir proyectos de lenguajes de programación específicos. Por ejemplo, PyCharm para Python e IntelliJ para Java, etc. Se parecen mucho, pero son ligeramente distintas. Además, no necesariamente tienen la misma versión equivalente a la más reciente (por la reproducibilidad de las compilaciones, no necesariamente actualizo a la última versión). Eso provoca muchos problemas con matices.

También, por mis preocupaciones sobre usar una herramienta de software que conoce mi identidad (requiere iniciar sesión) y tiene mucho acceso a mi trabajo (mi computadora y mi código fuente), adoptar las versiones más recientes de los productos de JetBrains a menudo se ha convertido en un obstáculo grave, porque las versiones nuevas suelen exigir inicio de sesión. Así que aquí llega la oportunidad de tirar por la ventana, de una sola vez, todas esas molestias del _software comercial_.

Siempre he tenido un gran problema con que un IDE sea software comercial. Por los incentivos del negocio, el software tiende a encerrarte y a explotarte para obtener ganancias siempre que puede. O quizá simplemente tengo un problema con el software comercial en general, o incluso con el _concepto de comercio_ en sí. Con mi reciente despertar espiritual, ya no creo en el sistema monetario moderno. Pero ese es un tema para otro día.