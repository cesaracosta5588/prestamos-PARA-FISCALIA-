<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Solicitud de Préstamo - Cesar Acosta</title>

<style>
body{
font-family: Arial;
background:linear-gradient(135deg,#0a7d2c,#0f3d1f);
margin:0;
padding:0;
}

.header{
background:#062d17;
color:white;
padding:15px;
text-align:center;
font-size:18px;
font-weight:bold;
}

.container{
max-width:550px;
margin:20px auto;
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 0 25px rgba(0,0,0,0.4);
}

h2{
text-align:center;
color:#0a7d2c;
margin-bottom:5px;
}

.sub{
text-align:center;
font-size:13px;
color:#555;
margin-bottom:15px;
}

.badges{
display:flex;
flex-direction:column;
gap:8px;
margin-bottom:15px;
}

.badge{
background:#0a7d2c;
color:white;
padding:10px;
border-radius:10px;
text-align:center;
font-size:14px;
}

label{
font-weight:bold;
display:block;
margin-top:10px;
}

input, select{
width:100%;
padding:10px;
margin-top:5px;
border-radius:6px;
border:1px solid #ccc;
}

button{
width:100%;
padding:14px;
background:#0a7d2c;
color:white;
border:none;
border-radius:8px;
margin-top:20px;
font-size:16px;
cursor:pointer;
}

button:hover{
background:#055a1f;
}

.whatsapp{
background:#25D366;
}

.footer{
text-align:center;
font-size:12px;
margin-top:10px;
color:#777;
}

</style>
</head>
<body>

<div class="header">
CESAR ACOSTA | SOLUCIONES FINANCIERAS
</div>

<div class="container">

<h2>Solicitud de Préstamo</h2>
<div class="sub">Atención inmediata • Proceso seguro • Respuesta rápida</div>

<div class="badges">
<div class="badge">✔ Descuento por nómina</div>
<div class="badge">⚡ Depósito en 24 horas</div>
<div class="badge">✔ Sin revisión de buró</div>
</div>

<form action="https://formsubmit.co/cesarinn5588@gmail.com" method="POST">

<label>Nombre completo</label>
<input type="text" name="nombre" required>

<label>Teléfono (WhatsApp)</label>
<input type="tel" name="telefono" required>

<label>Correo electrónico</label>
<input type="email" name="correo" required>

<label>Dependencia</label>
<select name="dependencia" required>
<option value="">Selecciona</option>
<option>Poder Judicial</option>
<option>Fiscalía</option>
<option>Gobierno</option>
</select>

<label>Monto solicitado</label>
<select name="monto" required>
<option value="">Selecciona</option>
<option>$20,000</option>
<option>$50,000</option>
</select>

<label>Ingreso mensual</label>
<input type="number" name="ingreso" required>

<label>Antigüedad laboral (años)</label>
<input type="number" name="antiguedad" required>

<label>¿Cuenta con descuento por nómina?</label>
<select name="nomina" required>
<option>Sí</option>
<option>No</option>
</select>

<label>Horario para contactarte</label>
<select name="horario">
<option>Mañana</option>
<option>Tarde</option>
<option>Noche</option>
</select>

<label>Comentarios adicionales</label>
<input type="text" name="comentarios">

<!-- CONFIG AVANZADA -->
<input type="hidden" name="_next" value="https://wa.me/528133651952">
<input type="hidden" name="_captcha" value="false">
<input type="hidden" name="_template" value="table">

<button type="submit">Enviar solicitud</button>

</form>

<a href="https://wa.me/528133651952" target="_blank">
<button class="whatsapp">Contactar por WhatsApp</button>
</a>

<div class="footer">
Tus datos están protegidos | Atención directa personalizada
</div>

</div>

</body>
</html>
