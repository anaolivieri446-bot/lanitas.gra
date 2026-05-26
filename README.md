# lanitas.gra[lanitas2.html](https://github.com/user-attachments/files/28280751/lanitas2.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lanitas</title>

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    body{
      background:#f5efe8;
      color:#3e2f2b;
    }

    header{
      background:linear-gradient(135deg,#7a5c4d,#b08968);
      color:white;
      padding:60px 20px;
      text-align:center;
    }

    header h1{
      font-size:4rem;
      margin-bottom:10px;
      letter-spacing:2px;
    }

    header p{
      font-size:1.2rem;
    }

    .share-box{
      margin-top:20px;
    }

    .share-btn{
      display:inline-block;
      margin-top:10px;
      padding:12px 20px;
      background:white;
      color:#7a5c4d;
      border-radius:12px;
      text-decoration:none;
      font-weight:bold;
      transition:0.3s;
    }

    .share-btn:hover{
      background:#f0e0d4;
    }

    .admin-login{
      width:90%;
      max-width:500px;
      margin:30px auto;
      background:white;
      padding:25px;
      border-radius:20px;
      box-shadow:0 5px 15px rgba(0,0,0,0.1);
    }

    .admin-panel{
      display:none;
      width:90%;
      max-width:900px;
      margin:30px auto;
      background:white;
      padding:25px;
      border-radius:20px;
      box-shadow:0 5px 15px rgba(0,0,0,0.1);
    }

    .admin-panel h2,
    .admin-login h2{
      color:#7a5c4d;
      margin-bottom:20px;
    }

    .form-group{
      margin-bottom:15px;
    }

    label{
      display:block;
      margin-bottom:5px;
      font-weight:bold;
    }

    input,
    textarea{
      width:100%;
      padding:12px;
      border-radius:10px;
      border:1px solid #ccc;
    }

    button{
      background:#7a5c4d;
      color:white;
      border:none;
      padding:12px 20px;
      border-radius:10px;
      cursor:pointer;
      font-size:1rem;
      transition:0.3s;
    }

    button:hover{
      background:#5f463a;
    }

    .productos{
      width:90%;
      max-width:1200px;
      margin:40px auto;
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
      gap:25px;
    }

    .card{
      background:white;
      border-radius:20px;
      overflow:hidden;
      box-shadow:0 5px 15px rgba(0,0,0,0.1);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-5px);
    }

    .card img{
      width:100%;
      height:360px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
    }

    .card-content h3{
      color:#7a5c4d;
      margin-bottom:10px;
    }

    .card-content p{
      color:#555;
      margin-bottom:20px;
    }

    .whatsapp-btn{
      display:inline-block;
      background:#25D366;
      color:white;
      padding:12px 18px;
      border-radius:10px;
      text-decoration:none;
      font-weight:bold;
    }

    .delete-btn{
      background:#c0392b;
      width:100%;
      margin-top:15px;
      display:none;
    }

    footer{
      margin-top:50px;
      background:#7a5c4d;
      color:white;
      text-align:center;
      padding:25px;
    }

    @media(max-width:768px){

      header h1{
        font-size:2.5rem;
      }

    }

  </style>
</head>

<body>

<header>

  <h1>Lanitas</h1>

  <p>Chals tejidos al crochet hechos artesanalmente ✨</p>

  <div class="share-box">

    <p>Compartí la página con tus clientes</p>

    <button class="share-btn" onclick="compartirPagina()">
      Compartir Página
    </button>

  </div>

</header>


<!-- LOGIN ADMIN -->

<section class="admin-login">

  <h2>Ingreso administrador</h2>

  <div class="form-group">
    <label>Contraseña</label>
    <input type="password" id="adminPass" placeholder="Ingresa la contraseña">
  </div>

  <button onclick="loginAdmin()">
    Entrar al panel
  </button>

</section>


<!-- PANEL ADMIN -->

<section class="admin-panel" id="adminPanel">

  <h2>Panel de administración</h2>

  <div class="form-group">
    <label>Nombre del chal</label>
    <input type="text" id="nombre" placeholder="Ej: Chal Boho Beige">
  </div>

  <div class="form-group">
    <label>Descripción</label>
    <textarea id="descripcion" rows="4"></textarea>
  </div>

  <div class="form-group">
    <label>Imagen</label>
    <input type="file" id="imagen">
  </div>

  <button onclick="agregarProducto()">
    Agregar Chal
  </button>

</section>


<!-- PRODUCTOS -->

<section class="productos" id="productos"></section>


<footer>

  <p>Lanitas © Crochet Artesanal</p>

</footer>


<script>

  // CAMBIA ESTA CONTRASEÑA
  const contraseñaAdmin = "lanitas2026";

  const numeroWhatsapp = "5492617000626";

  let adminActivo = false;

  let productos = JSON.parse(localStorage.getItem("productosLanitas")) || [

    {
      nombre:"Chal Marrón Texturado",
      descripcion:"Diseño elegante tejido al crochet con relieve artesanal.",
      imagen:"image(2).png"
    },

    {
      nombre:"Chal Beige Boho",
      descripcion:"Modelo bohemio con flecos y tejido liviano.",
      imagen:"image(3).png"
    },

    {
      nombre:"Chal Negro Clásico",
      descripcion:"Diseño sofisticado en negro con flecos largos.",
      imagen:"image(4).png"
    }

  ];


  function guardarProductos(){

    localStorage.setItem(
      "productosLanitas",
      JSON.stringify(productos)
    );

  }


  function renderProductos(){

    const contenedor = document.getElementById("productos");

    contenedor.innerHTML = "";

    productos.forEach((producto,index)=>{

      const mensaje = encodeURIComponent(
        `Hola! Quiero consultar el precio del "${producto.nombre}" de Lanitas`
      );

      contenedor.innerHTML += `

        <div class="card">

          <img src="${producto.imagen}" alt="${producto.nombre}">

          <div class="card-content">

            <h3>${producto.nombre}</h3>

            <p>${producto.descripcion}</p>

            <a 
              class="whatsapp-btn"
              href="https://wa.me/${numeroWhatsapp}?text=${mensaje}"
              target="_blank"
            >
              Consultar precio
            </a>

            <button 
              class="delete-btn"
              id="delete-${index}"
              onclick="eliminarProducto(${index})"
            >
              Eliminar
            </button>

          </div>

        </div>

      `;
    });

    if(adminActivo){

      document.querySelectorAll(".delete-btn").forEach(btn=>{
        btn.style.display = "block";
      });

    }

  }


  function loginAdmin(){

    const pass = document.getElementById("adminPass").value;

    if(pass === contraseñaAdmin){

      adminActivo = true;

      document.getElementById("adminPanel").style.display = "block";

      renderProductos();

      alert("Modo administrador activado");

    }else{

      alert("Contraseña incorrecta");

    }

  }


  function agregarProducto(){

    const nombre = document.getElementById("nombre").value;

    const descripcion = document.getElementById("descripcion").value;

    const imagenInput = document.getElementById("imagen");


    if(!nombre || !descripcion || !imagenInput.files[0]){

      alert("Completa todos los campos");

      return;

    }

    const reader = new FileReader();

    reader.onload = function(e){

      productos.push({

        nombre:nombre,
        descripcion:descripcion,
        imagen:e.target.result

      });

      guardarProductos();

      renderProductos();

      document.getElementById("nombre").value = "";
      document.getElementById("descripcion").value = "";
      document.getElementById("imagen").value = "";

    }

    reader.readAsDataURL(imagenInput.files[0]);

  }


  function eliminarProducto(index){

    productos.splice(index,1);

    guardarProductos();

    renderProductos();

  }


  function compartirPagina(){

    const url = window.location.href;

    navigator.clipboard.writeText(url);

    alert("Link copiado para compartir");

  }


  renderProductos();

</script>

</body>
</html>
