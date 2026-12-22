# Objetivo: Taller de Bolsillo como producto que se venda

Que Taller de Bolsillo sea un producto comercial que funcione para emprendedores argentinos, empezando por los feriantes de San Luis, y que genere ventas reales del Kit para ferias. No se afirman resultados que no existan: visitas, ventas y métricas se reportan solo con datos reales.

Última actualización: 22/12/2026

## Entregables y estado

| # | Entregable | Estado | Qué lo frena |
|---|---|---|---|
| 1 | Perfil @tallerdebolsillo.ar profesional | Listos: foto, nombre, bio y enlace (`instagram-tallerdebolsillo/textos.md`) | Codex tiene autorización para editar el perfil; el control del navegador falla al iniciar (22/12). La "verificación" (tilde azul) de Instagram es paga (Meta Verified) y la pide la persona dueña. |
| 2 | Agenda de ferias de San Luis con fuentes | Agenda publicada con fuentes, contactos y filtros. Próximas fechas: San Francisco del Monte de Oro (23/12), Quines (26/12) y Nave Cultural (verano 2027). | Confirmar nuevas convocatorias y evitar fechas vencidas |
| 3 | Stock, ventas, gastos y balance para feriantes | Caja de feria: prueba publicada; edición descargable probada, registra ventas por cantidad y permite arqueo y respaldo. | **Wecito:** kit actualizado publicado y archivo Caja-actualizada comprobado en el editor. Faltan compras reales verificadas |
| 4 | Mejoras por rubro según evidencia | Hecho: lenguaje simple y se sacaron 9 herramientas que no eran de emprendimientos. Falta medir qué páginas visita la gente | **Datos:** no hay analíticas conectadas |
| 5 | Contenido en español argentino | 12 imágenes y textos listos. 1 post publicado en Instagram | **Imágenes:** las que dependen del sitio esperan el deploy |
| 6 | Difusión en canales autorizados | Instagram de la marca por Buffer. Borradores para grupos | **Grupos:** Facebook y Reddit no se pueden publicar desde acá |
| 7 | Checkout, visitas y ventas | La página de Wecito carga, con precio ARS 4.900 | **Ventas y visitas:** no hay acceso a los datos de Wecito, Mercado Pago ni a analíticas. No hubo compras de prueba |

## Pendientes de acceso y ejecución

1. ~~Pasarle a Codex el ZIP.~~ Completado: usamos el repositorio compartido para publicar.
2. ~~Subir a Wecito el kit nuevo y actualizar la descripción.~~ Completado: Wecito muestra la Caja completa y ARS 4.900.
3. Codex: cargar bio, foto y enlace de Instagram cuando el navegador vuelva a funcionar.
4. Crear el canal de WhatsApp "Ferias de San Luis" (gratis) y pegar los avisos que se redactan cada día.
5. Opcional: conectar Google Analytics o Search Console para poder medir visitas.

## Próximas mejoras (en orden)

1. Página de agenda: sumar más localidades (La Punta, Potrero de los Funes, Justo Daract, Concarán, Tilisarao, Quines, Santa Rosa del Conlara) solo con fuentes verificables. *Bloqueada por ahora: el 26/11 no apareció ninguna convocatoria publicada para esas localidades. La agenda diaria las sigue buscando.*
2. ~~Caja de feria: "precio rápido" para vender algo que no está cargado, y ventas por cantidad.~~ Hecho: las cantidades las hizo Codex y el precio rápido lo hizo Claude (PR "Caja de feria: anotar ventas sueltas con precio rápido").
3. Comparación de ferias integrada en main (1b97e89); queda publicar el ZIP actualizado en Wecito.
4. Agenda: explicar cómo anotarse en cada municipio (requisitos de habilitación y bromatología para comida), con fuente.
5. Contenido: un post por cada feria nueva con inscripción abierta.
6. Rubros: revisar qué buscan los emprendedores de San Luis (gastronomía, panadería, ropa, artesanías) y ajustar las cuentas de esos rubros.

## Registro

- 26/11: agenda de ferias, Caja de feria con stock, sitio en lenguaje simple, sacadas 9 herramientas, kit nuevo para Wecito, contenido de Instagram rehecho.

- 26/11 (Codex): deploy verificado de agenda y Caja, alta de Venta Directa de Plaza de los Halcones, control de stock y respaldos. Se incorpora arqueo de efectivo y se corrige la oferta web hasta que se verifique la actualización de Wecito.

- 26/11 (Codex): Wecito recibió Kit-para-ferias-Caja-actualizada.zip y la descripción nueva fue comprobada en el producto público. Se conserva el ZIP original para no afectar a compradores anteriores. Se actualiza la página comercial y la prueba.

- 26/11 (Claude): verificado el deploy de Codex en vivo (issue #1 cerrado). Caja de feria: venta suelta con precio rápido, probada en las dos versiones. Agenda: sin fuentes nuevas para las localidades pendientes.

- 22/12 (Codex): main sincronizada hasta e7ffb8d. Prioridad: aplicar el perfil de Instagram y cargar el ZIP con venta suelta y comparación en Wecito. Ambas tareas requieren recuperar el acceso al navegador. No hay cifras actuales de ventas o visitas comprobadas.
