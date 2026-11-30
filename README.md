# Proyecto_Flask
examen final 
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    background-color: #f1f2f4;
    font-family: Arial, Helvetica, sans-serif;
    color: #333;
}

/* ---------- Menú principal ---------- */
body.menu {
    background-color: #efeff0;
}

.botones {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    margin-top: 80px;
}

.boton-menu {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 150px;
    height: 150px;
    color: #fff;
    font-family: "Times New Roman", serif;
    font-size: 18px;
    text-decoration: none;
    transition: transform 0.15s, filter 0.15s;
}

.boton-menu:hover {
    transform: scale(1.05);
    filter: brightness(1.1);
}

.boton-menu.ej1 {
    background-color: #ae0eb0;
}

.boton-menu.ej2 {
    background-color: #8dc921;
}

/* ---------- Formularios ---------- */
.tarjeta {
    max-width: 560px;
    margin: 20px auto;
    padding: 20px 25px 25px;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
}

.tarjeta h1 {
    margin: 25px 0 15px;
    text-align: center;
    font-size: 34px;
    color: #2f2f2f;
}

label {
    display: block;
    margin: 10px 0 4px;
    text-align: center;
    color: #555;
}

input {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
}

input:focus {
    outline: none;
    border-color: #007bff;
    box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.2);
}

.centro {
    margin-top: 15px;
    text-align: center;
}

.boton {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    background-color: #007bff;
    color: #fff;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
}

.boton:hover {
    background-color: #0066d6;
}

/* ---------- Resultados ---------- */
.resultado {
    margin-top: 18px;
}

.resultado p {
    margin: 12px 0;
}

p.resultado.exito {
    color: #1d7a2f;
    font-weight: bold;
}

p.resultado.error {
    color: #b3261e;
}

.volver {
    margin-top: 20px;
    text-align: center;
    font-size: 14px;
}

.volver a {
    color: #007bff;
    text-decoration: none;
}

.volver a:hover {
    text-decoration: underline;
}
**
