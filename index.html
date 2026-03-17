<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Ten una cita conmigo</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>

<style>
    body{
        text-align:center;
        font-family: Arial;
        background:#0024b5;
        overflow:hidden;
    }

    h1{
        margin-top:40px;
        font-size:50px;
        color:white;
    }

    img{
        width:400px;
        margin:30px;
    }

    .buttons{
        margin-top:10px;
        position:relative;
    }

    button{
        padding:10px 20px;
        font-size:18px;
        margin:10px;
        cursor:pointer;
        border:none;
        border-radius:10px;
    }

    #yes{
        background:#4CAF50;
        color:white;
    }

    #no{
        background:#f44336;
        color:white;
        position:absolute;
    }

    #message{
        display:none;
        font-size:30px;
        margin-top:30px;
        color:white;
        font-family: 'Pacifico', cursive;
        font-weight: bold;
    }

    /* 🔥 ocultos al inicio para animación */
    #title, #gif, #buttons{
        opacity:0;
    }


    @keyframes floatUp{
        0%{
            transform: translateY(0) scale(1);
            opacity: 1;
        }
        100%{
            transform: translateY(-100vh) scale(1.5);
            opacity: 0;
        }
    }

</style>
</head>

<body>

<h1 id="title">Ten una cita conmigo</h1>

<img id="gif" src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExeTduamZvcmh0bmdrZHY5YTVub2swZ244bXBtbXNmemNlcnUzbmlmOSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/I1nwVpCaB4k36/giphy.gif">

<div class="buttons" id="buttons">
    <button id="yes">Sí</button>
    <button id="no">No</button>
</div>

<div id="message">Sabía que me dirías que sí </div>

<script>

const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const message = document.getElementById("message");


// 🔥 ANIMACIÓN INICIAL
window.addEventListener("load", () => {

    let tl = gsap.timeline();

    tl.fromTo("#title", 
        {y: -100, opacity: 0}, 
        {y: 0, opacity: 1, duration: 1}
    )

    .fromTo("#gif", 
        {scale: 0, opacity: 0}, 
        {scale: 1, opacity: 1, duration: 1, ease: "back.out(1.7)"}
    )

    .fromTo("#buttons", 
        {y: 50, opacity: 0}, 
        {y: 0, opacity: 1, duration: 0.8}
    );

    // latido del título
    gsap.to("#title", {
        scale: 1.05,
        repeat: -1,
        yoyo: true,
        duration: 0.3
    });
});


// 😈 BOTÓN NO SE ESCAPA
noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);

    gsap.to(noBtn, {
        x: x,
        y: y,
        duration: 2.5
    });
});





yesBtn.addEventListener("click", () => {

    // ocultar botones
    gsap.to(".buttons", {
        opacity:0,
        duration:0.35,
        onComplete: () => {
            document.querySelector(".buttons").style.display="none";
        }
    });

    // 🔥 cambiar GIF
    const gif = document.getElementById("gif");

    gif.src = "https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif"; // puedes cambiar este

    // animación del nuevo GIF
    gsap.fromTo(gif,
        {scale:1, rotation: -20},
        {scale:1, rotation:0, duration:0.8, ease:"back.out(1.7)"}
    );

    // mostrar mensaje
    message.style.display="block";

    gsap.from(message, {
        opacity:0,
        y:50,
        duration:1
    });
});
   


</script>

</body>
</html>