# Objetivo: Taller de Bolsillo como producto que se venda

Que Taller de Bolsillo sea un producto comercial que funcione para emprendedores argentinos, empezando por los feriantes de San Luis, y que genere ventas reales del Kit para ferias. No se afirman resultados que no existan: visitas, ventas y métricas se reportan solo con datos reales.

Última actualización: 26/11/2026

## Entregables y estado

| # | Entregable | Estado | Qué lo frena |
|---|---|---|---|
| 1 | Perfil @tallerdebolsillo.ar profesional | Listos: foto, nombre, bio y enlace (`instagram-tallerdebolsillo/textos.md`) | **Lo tiene que cargar la persona dueña:** Buffer no edita perfiles y no hay otra herramienta. La "verificación" (tilde azul) de Instagram es paga (Meta Verified) y la pide la persona dueña. |
| 2 | Agenda de ferias de San Luis con fuentes | Página `ferias-san-luis.html` publicada con cinco ferias y enlaces de verificación. | Confirmar nuevas convocatorias y evitar fechas vencidas |
| 3 | Stock, ventas, gastos y balance para feriantes | Caja de feria: prueba publicada; edición descargable probada, registra ventas por cantidad y permite arqueo y respaldo. | **Wecito:** kit actualizado publicado y archivo Caja-actualizada comprobado en el editor. Faltan compras reales verificadas |
| 4 | Mejoras por rubro según evidencia | Hecho: lenguaje simple y se sacaron 9 herramientas que no eran de emprendimientos. Falta medir qué páginas visita la gente | **Datos:** no hay analíticas conectadas |
| 5 | Contenido en español argentino | 12 imágenes y textos listos. 1 post publicado en Instagram | **Imágenes:** las que dependen del sitio esperan el deploy |
| 6 | Difusión en canales autorizados | Instagram de la marca por Buffer. Borradores para grupos | **Grupos:** Facebook y Reddit no se pueden publicar desde acá |
| 7 | Checkout, visitas y ventas | La página de Wecito carga, con precio ARS 4.900 | **Ventas y visitas:** no hay acceso a los datos de Wecito, Mercado Pago ni a analíticas. No hubo compras de prueba |

## Lo que solo puede hacer la persona dueña

1. ~~Pasarle a Codex el ZIP.~~ Completado: usamos el repositorio compartido para publicar.
2. ~~Subir a Wecito el kit nuevo y actualizar la descripción.~~ Completado: Wecito muestra la Caja completa y ARS 4.900.
3. Cargar la bio, la foto y el enlace del perfil de Instagram.
4. Crear el canal de WhatsApp "Ferias de San Luis" (gratis) y pegar los avisos que se redactan cada día.
5. Opcional: conectar Google Analytics o Search Console para poder medir visitas.

## Próximas mejoras (en orden)

1. Página de agenda: sumar más localidades (La Punta, Potrero de los Funes, Justo Daract, Concarán, Tilisarao, Quines, Santa Rosa del Conlara) solo con fuentes verificables. *Bloqueada por ahora: el 26/11 no apareció ninguna convocatoria publicada para esas localidades. La agenda diaria las sigue buscando.*
2. ~~Caja de feria: "precio rápido" para vender algo que no está cargado, y ventas por cantidad.~~ Hecho: las cantidades las hizo Codex y el precio rápido lo hizo Claude (PR "Caja de feria: anotar ventas sueltas con precio rápido").
3. ~~Caja de feria: comparar ferias ("¿en cuál me fue mejor?") con un gráfico simple.~~ Hecho (PR #5, falta publicar).
4. Agenda: explicar cómo anotarse en cada municipio (requisitos de habilitación y bromatología para comida), con fuente.
5. Contenido: un post por cada feria nueva con inscripción abierta.
6. Rubros: revisar qué buscan los emprendedores de San Luis (gastronomía, panadería, ropa, artesanías) y ajustar las cuentas de esos rubros.

## Registro

- 26/11: agenda de ferias, Caja de feria con stock, sitio en lenguaje simple, sacadas 9 herramientas, kit nuevo para Wecito, contenido de Instagram rehecho.

- 26/11 (Codex): deploy verificado de agenda y Caja, alta de Venta Directa de Plaza de los Halcones, control de stock y respaldos. Se incorpora arqueo de efectivo y se corrige la oferta web hasta que se verifique la actualización de Wecito.

- 26/11 (Codex): Wecito recibió Kit-para-ferias-Caja-actualizada.zip y la descripción nueva fue comprobada en el producto público. Se conserva el ZIP original para no afectar a compradores anteriores. Se actualiza la página comercial y la prueba.

- 26/11 (Claude): verificado el deploy de Codex en vivo (issue #1 cerrado). Caja de feria: venta suelta con precio rápido, probada en las dos versiones. Agenda: sin fuentes nuevas para las localidades pendientes.

- 27/11 (Claude): portada con las próximas ferias (salen de ferias.json), botón "Pasalo por WhatsApp" en cada feria, archivo para agendar la feria de Juana Koslay en el celular, captura real del cierre de caja en la página del kit y sacado el enlace a la versión en inglés de la portada. Post de Juana Koslay programado en Instagram para el 27/11 a las 19:00.

- 28/11 (Claude): Caja de feria compara tus ferias ("¿En cuál te fue mejor?") con barras: cuánto te dejó o perdiste cada una, cuánto vendiste y cuál fue la mejor. Probada a 360 px con cuentas a mano. El post "¿Te conviene ir?" sigue sin programar: falta el ok de la persona dueña en Buffer.
- 29/11 (Claude): Caja de feria: la fecha de la feria se tomaba en hora UTC y después de las 21 quedaba con el día siguiente; ahora usa la hora del celular y se muestra como dd/mm/aaaa. Requisitos para vender comida (carnet de manipulador): bloqueado, los sitios de la norma provincial y de Villa Mercedes no están permitidos en la red del entorno.
- 30/11 (Claude): agenda con feria nueva: Festival de cierre de la Nave Cultural (Ciudad de San Luis, domingo 6/12, 17 a 21:30, inscripción por formulario). Fuente: Agencia de Noticias San Luis, 30/11/2026.
- 04/12 (Claude): agenda con Feria Navideña en Merlo (5 al 8/12, desde las 18, Mercado Merlino). La nota no dice cómo anotarse. Fuente: Agencia de Noticias San Luis, 03/12/2026.
