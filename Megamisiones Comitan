<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sistema de Pedidos por Comunidades</title>
  <style>
    :root{
      --amarillo:#FFD700;
      --rojo:#E53935;
      --naranja:#FB8C00;
    }
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(135deg,var(--amarillo),var(--naranja));
      min-height:100vh;
    }
    header{
      background:var(--rojo);
      color:white;
      padding:1rem;
      text-align:center;
    }
    .container{
      max-width:1100px;
      margin:2rem auto;
      background:white;
      border-radius:12px;
      padding:2rem;
      box-shadow:0 10px 30px rgba(0,0,0,.2);
    }
    h2{color:var(--rojo)}
    .hidden{display:none}

    /* LOGIN / REGISTRO */
    form{
      display:grid;
      gap:1rem;
      max-width:400px;
      margin:auto;
    }
    input,select,button{
      padding:.7rem;
      border-radius:8px;
      border:1px solid #ccc;
      font-size:1rem;
    }
    button{
      background:var(--naranja);
      color:white;
      border:none;
      cursor:pointer;
    }
    button:hover{background:var(--rojo)}

    /* CATALOGO */
    .catalogo{
      display:grid;
      grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
      gap:1.5rem;
      margin-top:2rem;
    }
    .producto{
      border:2px solid var(--amarillo);
      border-radius:12px;
      padding:1rem;
      text-align:center;
    }
    .producto img{
      width:100%;
      height:140px;
      object-fit:cover;
      border-radius:8px;
      background:#f2f2f2;
    }
    .producto h4{margin:.5rem 0}

    /* PEDIDO */
    .pedido{
      margin-top:2rem;
      padding:1rem;
      border:2px dashed var(--naranja);
      border-radius:10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Sistema de Pedidos por Comunidades</h1>
    <p>Un representante por comunidad</p>
  </header>

  <div class="container">
    <!-- REGISTRO -->
    <section id="registro">
      <h2>Registro de Representante</h2>
      <form onsubmit="registrar(event)">
        <input type="text" id="nombre" placeholder="Nombre del representante" required />
        <select id="comunidad" required>
          <option value="">Selecciona tu comunidad</option>
          <option>Comunidad 1</option>
          <option>Comunidad 2</option>
          <option>Comunidad 3</option>
          <option>Comunidad 4</option>
          <option>Comunidad 5</option>
          <option>Comunidad 6</option>
          <option>Comunidad 7</option>
          <option>Comunidad 8</option>
        </select>
        <input type="password" id="password" placeholder="Contraseña" required />
        <button>Entrar</button>
      </form>
    </section>

    <!-- CATALOGO -->
    <section id="app" class="hidden">
      <h2 id="tituloComunidad"></h2>

      <h3>Catálogo</h3>
      <div class="catalogo">
        <!-- PRODUCTO EJEMPLO -->
        <div class="producto">
          <img src="" alt="Imagen del producto" />
          <h4>Nombre del producto</h4>
          <input type="number" min="0" placeholder="Cantidad" />
        </div>
        <!-- DUPLICA ESTE BLOQUE PARA MÁS PRODUCTOS -->
      </div>

      <div class="pedido">
        <h3>Pedido de la comunidad</h3>
        <p>Cuando termines, guarda o envía el pedido completo.</p>
        <button>Guardar pedido</button>
      </div>
    </section>
  </div>

  <script>
    const comunidadesRegistradas = {};

    function registrar(e){
      e.preventDefault();
      const nombre = document.getElementById('nombre').value;
      const comunidad = document.getElementById('comunidad').value;

      if(comunidadesRegistradas[comunidad]){
        alert('Esta comunidad ya tiene un representante registrado');
        return;
      }

      comunidadesRegistradas[comunidad] = nombre;
      document.getElementById('registro').classList.add('hidden');
      document.getElementById('app').classList.remove('hidden');
      document.getElementById('tituloComunidad').innerText = `Comunidad: ${comunidad}`;
    }
  </script>
</body>
</html>
