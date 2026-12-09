<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión y aplicación de las técnicas de redacción de textos publicitarios, titulares, eslóganes, formatos audiovisuales y figuras retóricas.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            'Una marca de termos destaca que sus productos conservan la temperatura durante la jornada. ¿Qué debe orientar la redacción del anuncio?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'La extensión del anuncio.', esCorrecta: false },
            {
              id: 'b',
              texto: 'El beneficio principal del producto.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La cantidad de ilustraciones.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'La ubicación del logotipo.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Un anuncio utiliza tecnicismos que dificultan la comprensión del beneficio. ¿Qué ajuste debe realizarse?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Ampliar las explicaciones técnicas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Agregar más características secundarias.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Sustituir el argumento de venta por un eslogan.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Emplear palabras familiares para el público objetivo.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'El encabezado de una pieza promete ahorro, pero el cuerpo del texto trata sobre la variedad de colores. ¿Qué debe corregirse?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La coherencia entre el encabezado y el cuerpo del texto.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'La extensión del nombre de la marca.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'La posición del logotipo.', esCorrecta: false },
            { id: 'd', texto: 'La cantidad de subtítulos.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            'Una empresa de transporte utiliza el titular <<Reserve su viaje con anticipación». ¿Qué tipo de titular predomina?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Indirecto.', esCorrecta: false },
            { id: 'b', texto: 'Noticia.', esCorrecta: false },
            { id: 'c', texto: 'Directo.', esCorrecta: true },
            { id: 'd', texto: 'Interrogativo.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Una tienda anuncia Dos cuadernos por el precio de uno». ¿Qué tipo de titular utiliza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'De segmentación.', esCorrecta: false },
            { id: 'b', texto: 'Promocional.', esCorrecta: true },
            { id: 'c', texto: 'Combinado.', esCorrecta: false },
            { id: 'd', texto: 'Interrogativo.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            'Una marca de colchones pregunta «¿Cuánto tiempo lleva sin descansar bien?». ¿Qué tipo de titular emplea?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Noticia.', esCorrecta: false },
            { id: 'b', texto: 'Directo.', esCorrecta: false },
            { id: 'c', texto: 'Promocional.', esCorrecta: false },
            { id: 'd', texto: 'Interrogativo.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Una empresa anuncia «Para docentes que trabajan desde casa». ¿Qué tipo de titular predomina?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'De segmentación.', esCorrecta: true },
            { id: 'b', texto: 'Noticia.', esCorrecta: false },
            { id: 'c', texto: 'Promocional.', esCorrecta: false },
            { id: 'd', texto: 'Directo.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Una marca anuncia la incorporación de una nueva función a su aplicación. ¿Qué tipo de titular resulta pertinente para comunicar la novedad?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Interrogativo.', esCorrecta: false },
            { id: 'b', texto: 'De segmentación.', esCorrecta: false },
            { id: 'c', texto: 'Noticia.', esCorrecta: true },
            { id: 'd', texto: 'Indirecto.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            'Una frase breve ubicada debajo del titular comunica un beneficio secundario. ¿Qué elemento cumple esta función?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Eslogan.', esCorrecta: false },
            { id: 'b', texto: 'Subtítulo.', esCorrecta: true },
            { id: 'c', texto: 'Cuerpo de texto.', esCorrecta: false },
            { id: 'd', texto: 'Nombre de marca.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Una pieza requiere ampliar la información del titular y explicar las características del servicio. ¿Qué elemento debe desarrollarse?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Antetítulo.', esCorrecta: false },
            { id: 'b', texto: 'Eslogan.', esCorrecta: false },
            { id: 'c', texto: 'Nombre de marca.', esCorrecta: false },
            { id: 'd', texto: 'Cuerpo de texto.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'El cuerpo de un anuncio de calzado desarrolla los beneficios de amortiguación mencionados en el titular. ¿Qué técnica utiliza?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Línea directa.', esCorrecta: true },
            { id: 'b', texto: 'Diálogo.', esCorrecta: false },
            { id: 'c', texto: 'Narración.', esCorrecta: false },
            { id: 'd', texto: 'Comparación.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'En una pieza gráfica, un personaje se dirige personalmente al lector para explicar el producto. ¿Qué técnica de redacción aplica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Narración.', esCorrecta: false },
            { id: 'b', texto: 'Línea directa.', esCorrecta: false },
            { id: 'c', texto: 'Diálogo.', esCorrecta: true },
            { id: 'd', texto: 'Enumeración.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Un anuncio afirma que un filtro reduce el consumo de agua en un 30%. ¿Qué acción fortalece la credibilidad del mensaje?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Repetir el porcentaje en el eslogan.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Respaldar la afirmación con datos verificables.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Incluir expresiones superlativas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cambiar la afirmación al tiempo futuro.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'El titular de un anuncio destaca la resistencia de una mochila. ¿Qué recurso gráfico refuerza mejor el mensaje?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Una ilustración de la sede administrativa.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Una fotografía del equipo comercial.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Una composición con productos de otras categorías.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Una representación de la mochila soportando una carga.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'Una empresa desea crear una frase permanente que acompañe su logotipo y refuerce su posicionamiento. ¿Qué elemento requiere?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Eslogan.', esCorrecta: true },
            { id: 'b', texto: 'Subtítulo.', esCorrecta: false },
            { id: 'c', texto: 'Titular noticia.', esCorrecta: false },
            { id: 'd', texto: 'Cuerpo de texto.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Un video explica paso a paso el funcionamiento de una herramienta y sus ventajas. ¿Qué formato audiovisual utiliza?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Testimonial.', esCorrecta: false },
            { id: 'b', texto: 'Música y canto.', esCorrecta: false },
            { id: 'c', texto: 'Demostración.', esCorrecta: true },
            { id: 'd', texto: 'Narración.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Un anuncio audiovisual presenta a un usuario satisfecho que relata su experiencia con un servicio. ¿Qué formato predomina?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Animación.', esCorrecta: false },
            { id: 'b', texto: 'Testimonial.', esCorrecta: true },
            { id: 'c', texto: 'Demostración.', esCorrecta: false },
            { id: 'd', texto: 'Música y canto.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'La voz de un anuncio repite exactamente las acciones representadas en el video. ¿Qué ajuste permite aprovechar mejor el formato?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Agregar una descripción más extensa de cada acción.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Sustituir los diálogos por información no relacionada.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Repetir el titular durante toda la pieza.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Incorporar información verbal que complemente las acciones.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una marca de ropa utiliza la expresión «Suave como una nube». ¿Qué figura retórica emplea?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Símil.', esCorrecta: true },
            { id: 'b', texto: 'Hipérbole.', esCorrecta: false },
            { id: 'c', texto: 'Metáfora.', esCorrecta: false },
            { id: 'd', texto: 'Metonimia.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Una campaña de reciclaje presenta el mensaje <<El planeta pide ayuda». ¿Qué figura retórica predomina?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Elipsis.', esCorrecta: false },
            { id: 'b', texto: 'Antítesis.', esCorrecta: false },
            { id: 'c', texto: 'Personificación.', esCorrecta: true },
            { id: 'd', texto: 'Símil.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión del componente formativo.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
