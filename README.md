[index1.html](https://github.com/user-attachments/files/31626382/index1.html)

<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Paula Alejandra | Mis XV Años</title>

<style>

/* ==================================================
   CONFIGURACIÓN
================================================== */

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html,
body {
    width: 100%;
    height: 100%;
}

body {

    overflow: hidden;

    font-family: Georgia, serif;

    color: white;

    background:

        radial-gradient(
            circle at center,
            #3c79a8 0%,
            #163d69 45%,
            #06152e 100%
        );

}


/* ==================================================
   PORTADA
================================================== */

#portada {

    position: fixed;

    inset: 0;

    width: 100%;
    height: 100vh;

    display: flex;

    justify-content: center;

    align-items: center;

    text-align: center;

    z-index: 10;

    transition:

        opacity 1.2s ease,

        transform 1.2s ease;

}


.contenido {

    width: 90%;

    max-width: 700px;

    z-index: 20;

    animation:

        aparecer 2s ease;

}


@keyframes aparecer {

    from {

        opacity: 0;

        transform: translateY(30px);

    }

    to {

        opacity: 1;

        transform: translateY(0);

    }

}


/* ==================================================
   TEXTO SUPERIOR
================================================== */

.intro {

    font-size: 13px;

    letter-spacing: 4px;

    text-transform: uppercase;

    margin-bottom: 25px;

    text-shadow:

        0 0 10px white;

}


/* ==================================================
   NOMBRE
================================================== */

.nombre {

    font-family:

        "Brush Script MT",
        "Segoe Script",
        cursive;

    font-size:

        clamp(
            70px,
            14vw,
            135px
        );

    line-height: .85;

    text-shadow:

        0 0 10px white,

        0 0 30px #c5f3ff,

        0 0 60px #79d8ff;

    animation:

        brillo 3s
        ease-in-out
        infinite
        alternate;

}


@keyframes brillo {

    from {

        text-shadow:

            0 0 10px white,

            0 0 25px #bdeeff;

    }

    to {

        text-shadow:

            0 0 15px white,

            0 0 45px #a9eaff,

            0 0 80px #6bcfff;

    }

}


/* ==================================================
   XV
================================================== */

.xv {

    margin-top: 30px;

    font-size:

        clamp(
            22px,
            4vw,
            38px
        );

    letter-spacing: 7px;

    text-shadow:

        0 0 15px white,

        0 0 30px #9ee7ff;

}


/* ==================================================
   FRASE
================================================== */

.frase {

    margin-top: 25px;

    font-size: 17px;

    font-style: italic;

    line-height: 1.6;

    text-shadow:

        0 0 8px rgba(
            255,
            255,
            255,
            .8
        );

}


/* ==================================================
   BOTÓN
================================================== */

#comenzar {

    position: relative;

    margin-top: 40px;

    padding: 16px 40px;

    border-radius: 50px;

    border:

        1px solid
        rgba(
            255,
            255,
            255,
            .9
        );

    background:

        rgba(
            255,
            255,
            255,
            .12
        );

    color: white;

    font-family: Georgia, serif;

    font-size: 15px;

    letter-spacing: 3px;

    cursor: pointer;

    backdrop-filter: blur(10px);

    box-shadow:

        0 0 25px
        rgba(
            190,
            240,
            255,
            .6
        );

    transition:

        transform .4s ease,

        background .4s ease;

}


#comenzar:hover {

    transform: scale(1.08);

    background:

        rgba(
            255,
            255,
            255,
            .25
        );

}


/* ==================================================
   COPOS
================================================== */

.copo {

    position: fixed;

    top: -30px;

    color: white;

    pointer-events: none;

    user-select: none;

    z-index: 5;

    text-shadow:

        0 0 10px white,

        0 0 20px #a9eaff;

    animation:

        caer linear infinite;

}


@keyframes caer {

    0% {

        transform:

            translateY(-50px)
            translateX(0)
            rotate(0deg);

        opacity: 0;

    }

    10% {

        opacity: 1;

    }

    50% {

        transform:

            translateY(50vh)
            translateX(40px)
            rotate(180deg);

    }

    100% {

        transform:

            translateY(110vh)
            translateX(-40px)
            rotate(360deg);

        opacity: .2;

    }

}


/* ==================================================
   CRISTALES
================================================== */

.cristal {

    position: fixed;

    width: 70px;

    height: 110px;

    background:

        linear-gradient(

            135deg,

            rgba(
                255,
                255,
                255,
                .5
            ),

            rgba(
                120,
                220,
                255,
                .05
            )

        );

    clip-path:

        polygon(

            50% 0%,
            100% 35%,
            75% 100%,
            25% 100%,
            0% 35%

        );

    opacity: .35;

    filter:

        drop-shadow(

            0 0 15px
            rgba(
                190,
                240,
                255,
                .8
            )

        );

    animation:

        flotar 6s ease-in-out infinite;

}


.cristal1 {

    left: 5%;

    top: 20%;

}


.cristal2 {

    right: 5%;

    top: 25%;

    animation-delay: 2s;

}


.cristal3 {

    left: 10%;

    bottom: 15%;

    transform: scale(.6);

    animation-delay: 3s;

}


.cristal4 {

    right: 10%;

    bottom: 15%;

    transform: scale(.7);

    animation-delay: 1s;

}


@keyframes flotar {

    0%,
    100% {

        transform:

            translateY(0)
            rotate(5deg);

    }

    50% {

        transform:

            translateY(-20px)
            rotate(-5deg);

    }

}


/* ==================================================
   ESCENA DEL VIDEO
================================================== */

#video {

    position: fixed;

    inset: 0;

    width: 100%;

    height: 100vh;

    display: flex;

    flex-direction: column;

    justify-content: center;

    align-items: center;

    background:

        radial-gradient(

            circle at center,

            #3e83b5,

            #102f55 55%,

            #06152e

        );

    opacity: 0;

    visibility: hidden;

    transform: scale(1.05);

    transition:

        opacity 1.5s ease,

        transform 1.5s ease,

        visibility 1.5s;

    z-index: 20;

}


/* ==================================================
   TÍTULO VIDEO
================================================== */

.tituloVideo {

    position: absolute;

    top: 5%;

    font-family:

        "Brush Script MT",
        "Segoe Script",
        cursive;

    font-size:

        clamp(
            35px,
            6vw,
            60px
        );

    text-shadow:

        0 0 15px white,

        0 0 35px #8ee5ff;

}


/* ==================================================
   MARCO
================================================== */

.marco {

    width: 92%;

    max-width: 1000px;

    padding: 10px;

    border-radius: 25px;

    background:

        linear-gradient(

            135deg,

            rgba(
                255,
                255,
                255,
                .9
            ),

            rgba(
                150,
                230,
                255,
                .3
            ),

            rgba(
                255,
                255,
                255,
                .9
            )

        );

    box-shadow:

        0 0 30px
        rgba(
            200,
            245,
            255,
            .9
        ),

        0 0 80px
        rgba(
            100,
            210,
            255,
            .6
        );

}


/* ==================================================
   YOUTUBE
================================================== */

#youtube {

    display: block;

    width: 100%;

    aspect-ratio: 16 / 9;

    border: none;

    border-radius: 18px;

}


/* ==================================================
   TRANSICIÓN
================================================== */

#transicion {

    position: fixed;

    inset: 0;

    z-index: 100;

    pointer-events: none;

    opacity: 0;

    background:

        radial-gradient(

            circle,

            white 0%,

            #e4faff 15%,

            #8ee5ff 35%,

            #2c73a8 70%,

            #06152e 100%

        );

    transition:

        opacity 1s ease;

}


/* ==================================================
   ESTADO VIDEO
================================================== */

body.mostrarVideo #portada {

    opacity: 0;

    transform: scale(.9);

    pointer-events: none;

}


body.mostrarVideo #video {

    opacity: 1;

    visibility: visible;

    transform: scale(1);

}


/* ==================================================
   CELULAR
================================================== */

@media (max-width:600px) {

    .intro {

        font-size: 10px;

        letter-spacing: 3px;

    }

    .nombre {

        font-size: 72px;

    }

    .xv {

        font-size: 22px;

        letter-spacing: 5px;

    }

    .frase {

        font-size: 15px;

        padding: 0 15px;

    }

    #comenzar {

        margin-top: 30px;

        padding: 15px 30px;

    }

    .marco {

        width: 94%;

    }

}


/* ==================================================
   REDUCCIÓN DE MOVIMIENTO
================================================== */

@media (prefers-reduced-motion: reduce) {

    *,
    *::before,
    *::after {

        animation-duration: .01ms !important;

        animation-iteration-count: 1 !important;

        transition-duration: .01ms !important;

    }

}

</style>

</head>


<body>


<!-- ==================================================
     PORTADA
================================================== -->

<section id="portada">

    <div class="contenido">

        <div class="intro">

            Una historia mágica está
            a punto de comenzar

        </div>


        <div class="nombre">

            Paula<br>
            Alejandra

        </div>


        <div class="xv">

            MIS XV AÑOS

        </div>


        <div class="frase">

            Una noche de invierno,
            un sueño se hace realidad...

        </div>


        <button id="comenzar">

            ❄ COMENZAR ❄

        </button>

    </div>

</section>



<!-- ==================================================
     VIDEO
================================================== -->

<section id="video">

    <div class="tituloVideo">

        Paula Alejandra

    </div>


    <div class="marco">

        <iframe

            id="youtube"

            src="https://www.youtube.com/embed/JmPtPHn51SY?enablejsapi=1&rel=0"

            title="Paula Alejandra - Mis XV Años"

            allow="autoplay; encrypted-media; picture-in-picture"

            allowfullscreen>

        </iframe>

    </div>

</section>



<!-- ==================================================
     TRANSICIÓN
================================================== -->

<div id="transicion"></div>



<!-- ==================================================
     CRISTALES
================================================== -->

<div class="cristal cristal1"></div>

<div class="cristal cristal2"></div>

<div class="cristal cristal3"></div>

<div class="cristal cristal4"></div>



<script>


/* ==================================================
   CREAR COPOS
================================================== */

const simbolos = [
    "❄",
    "❅",
    "❆",
    "✦"
];


for (
    let i = 0;
    i < 50;
    i++
) {

    const copo =
        document.createElement(
            "div"
        );


    copo.className =
        "copo";


    copo.textContent =
        simbolos[
            Math.floor(
                Math.random()
                *
                simbolos.length
            )
        ];


    copo.style.left =
        Math.random() * 100 + "%";


    copo.style.fontSize =
        (
            8 +
            Math.random() * 18
        ) + "px";


    copo.style.animationDuration =
        (
            7 +
            Math.random() * 10
        ) + "s";


    copo.style.animationDelay =
        Math.random() * 8 + "s";


    document.body.appendChild(
        copo
    );

}



/* ==================================================
   BOTÓN COMENZAR
================================================== */

const boton =
    document.getElementById(
        "comenzar"
    );


const transicion =
    document.getElementById(
        "transicion"
    );


const video =
    document.getElementById(
        "youtube"
    );


boton.addEventListener(
    "click",
    function() {


        /* ------------------------------------------
           INICIAR TRANSICIÓN
        ------------------------------------------ */

        transicion.style.opacity =
            "1";


        /* ------------------------------------------
           CAMBIAR A VIDEO
        ------------------------------------------ */

        setTimeout(
            function() {

                document.body.classList.add(
                    "mostrarVideo"
                );


                transicion.style.opacity =
                    "0";


                /* ----------------------------------
                   INTENTAR REPRODUCIR VIDEO
                ---------------------------------- */

                video.contentWindow.postMessage(
                    JSON.stringify({

                        event:
                            "command",

                        func:
                            "playVideo",

                        args: []

                    }),
                    "*"
                );


            },
            1000
        );

    }
);


</script>


</body>

</html>
```
