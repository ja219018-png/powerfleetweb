[index.html](https://github.com/user-attachments/files/21946185/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>PowerFleet JG – Soluciones Integrales</title>
  <meta name="description" content="Llantas, GPS, servicios mecánicos, grúa y gestión de flotillas. Conectamos tu camino con seguridad y confianza." />
  <link rel="icon" type="image/png" href="assets/img/logo.png" />
  <style>
    :root { --azul:#0A2E6D; --gris:#4B4B4B; --gris2:#6B6B6B; --blanco:#FFFFFF; --verde:#2ECC71; --bg:#F5F7FA; }
    * { box-sizing:border-box }
    html { scroll-behavior:smooth }
    body { margin:0; font-family: system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,'Helvetica Neue',Arial,sans-serif; color:var(--gris); background:var(--bg)}
    header { position:sticky; top:0; z-index:50; background:rgba(255,255,255,.95); backdrop-filter:saturate(180%) blur(8px); border-bottom:1px solid #e9eef3 }
    .wrap { max-width:1120px; margin:0 auto; padding:0 20px }
    .nav { height:68px; display:flex; align-items:center; justify-content:space-between }
    .nav img { height:40px }
    .nav a { margin-left:20px; font-weight:600; color:var(--gris) }
    .nav a:hover { color:var(--azul) }
    .hero { position:relative; color:#fff }
    .hero::before { content:''; position:absolute; inset:0; background:linear-gradient(120deg,rgba(10,46,109,.75),rgba(10,46,109,.25)), url('assets/img/hero.jpg') center/cover no-repeat; filter:saturate(1.05) }
    .hero .inner { position:relative; z-index:1; padding:96px 0 }
    h1 { font-size: clamp(36px, 6vw, 56px); margin:0 0 8px 0; line-height:1.05; color:#fff }
    .sub { font-size: clamp(16px, 2.2vw, 22px); color:#e8f0ff; margin-bottom:28px; font-style:italic }
    .cta-row a { display:inline-block; margin-right:12px; padding:12px 18px; border-radius:8px; font-weight:700 }
    .btn-primary { background: var(--verde); color:#083b12 }
    .btn-outline { border:2px solid #fff; color:#fff }
    .btn-outline:hover { background:#fff; color:#0a2e6d }
    section { padding:64px 0 }
    h2 { color:var(--azul); font-size:clamp(24px,4vw,34px); margin:0 0 20px 0 }
    p.lead { font-size:18px; color:var(--gris2) }
    .grid { display:grid; grid-template-columns: repeat(12, 1fr); gap:20px }
    .card { grid-column:span 12; background:#fff; border:1px solid #edf0f4; border-radius:14px; overflow:hidden; box-shadow:0 6px 14px rgba(0,0,0,.05) }
    .card img { width:100%; height:220px; object-fit:cover; display:block }
    .card .pad { padding:18px }
    .badge { display:inline-block; background:rgba(10,46,109,.08); color:var(--azul); padding:4px 10px; border-radius:999px; font-size:12px; font-weight:700 }
    .kpis { display:grid; gap:16px; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)) }
    .kpi { background:#fff; border:1px solid #edf0f4; padding:16px; border-radius:12px }
    .contact { background: linear-gradient(180deg,#fff,#f5f7fa); border-top:1px solid #edf0f4 }
    .cta-card { background:#0A2E6D; color:#fff; border-radius:16px; padding:24px; display:flex; align-items:center; justify-content:space-between; gap:16px; flex-wrap:wrap }
    .cta-card a { color:#0A2E6D; background:#fff; padding:10px 14px; border-radius:10px; font-weight:700 }
    @media(min-width:720px) { .card { grid-column:span 6 } }
    @media(min-width:1000px) { .card { grid-column:span 4 } }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <div style="display:flex; align-items:center; gap:12px;">
        <img src="assets/img/logo.png" alt="PowerFleet JG logo" />
        <strong style="color:var(--azul)">PowerFleet JG</strong>
      </div>
      <nav>
        <a href="#servicios">Servicios</a>
        <a href="#planes">Planes</a>
        <a href="#nosotros">Nosotros</a>
        <a href="#formulario">Contacto</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="wrap inner">
      <h1>Soluciones integrales para tu flotilla</h1>
      <div class="sub">“Conectamos tu camino con seguridad y confianza”</div>
      <div class="cta-row">
        <a class="btn-primary" href="tel:5563587935">Llamar 55 6358 7935</a>
        <a class="btn-outline" href="mailto:ja219018@gmail.com">Escríbenos</a>
      </div>
    </div>
  </section>

  <section id="servicios">
    <div class="wrap">
      <h2>Servicios</h2>
      <p class="lead">Integramos llantas, GPS, mecánica, grúa y gestión de flotillas para reducir costos, mejorar seguridad y maximizar disponibilidad.</p>
      <div class="grid">
        <article class="card">
          <img src="assets/img/mecanico.jpg" alt="Servicios mecánicos" />
          <div class="pad">
            <span class="badge">Mecánica</span>
            <h3>Servicios Mecánicos</h3>
            <p>Mantenimiento preventivo y correctivo. Mecánica ligera y pesada para minimizar tiempos muertos.</p>
          </div>
        </article>
        <article class="card">
          <img src="assets/img/grua.jpg" alt="Grúa" />
          <div class="pad">
            <span class="badge">Asistencia 24/7</span>
            <h3>Servicio de Grúa</h3>
            <p>Cobertura local y nacional, respuesta rápida, seguridad y respaldo en carretera.</p>
          </div>
        </article>
        <article class="card">
          <img src="assets/img/gps.jpg" alt="GPS y rastreo" />
          <div class="pad">
            <span class="badge">Tecnología</span>
            <h3>GPS y Telemática</h3>
            <p>Rastreo en tiempo real, control de rutas, alertas y reportes para optimizar costos operativos.</p>
          </div>
        </article>
        <article class="card">
          <img src="assets/img/gestion.jpg" alt="Gestión de flotillas" />
          <div class="pad">
            <span class="badge">Operación</span>
            <h3>Gestión de Flotillas</h3>
            <p>Programación de mantenimiento, control de siniestros, métricas clave y tableros de control.</p>
          </div>
        </article>
        <article class="card">
          <img src="assets/img/quienes.jpg" alt="Llantas" />
          <div class="pad">
            <span class="badge">Llantas</span>
            <h3>Suministro de Llantas</h3>
            <p>Amplia gama, marcas confiables y disponibilidad inmediata para tu operación.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="planes">
    <div class="wrap">
      <h2>Paquetes y Planes</h2>
      <p class="lead">Elige el paquete que mejor se adapte a tu operación. Todos incluyen soporte y atención personalizada.</p>
      <div class="grid">
        <article class="card">
          <div class="pad">
            <span class="badge">Básico</span>
            <h3>Plan Básico</h3>
            <p>Llantas + GPS (rastreo en tiempo real) + Soporte básico.</p>
            <p><a href="#formulario" class="btn-quote" data-plan="Básico" style="display:inline-block;background:#0A2E6D;color:#fff;padding:10px 14px;border-radius:8px;font-weight:700">Cotizar ahora</a></p>
          </div>
        </article>
        <article class="card">
          <div class="pad">
            <span class="badge">Empresarial</span>
            <h3>Plan Empresarial</h3>
            <p>Llantas + GPS + Servicios Mecánicos + Asistencia de Grúa.</p>
            <p><a href="#formulario" class="btn-quote" data-plan="Empresarial" style="display:inline-block;background:#0A2E6D;color:#fff;padding:10px 14px;border-radius:8px;font-weight:700">Cotizar ahora</a></p>
          </div>
        </article>
        <article class="card">
          <div class="pad">
            <span class="badge">Premium</span>
            <h3>Plan Premium</h3>
            <p>Solución integral + Gestión de Flotillas con tableros y KPIs.</p>
            <p><a href="#formulario" class="btn-quote" data-plan="Premium" style="display:inline-block;background:#0A2E6D;color:#fff;padding:10px 14px;border-radius:8px;font-weight:700">Cotizar ahora</a></p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="nosotros">
    <div class="wrap">
      <h2>Quiénes Somos</h2>
      <div class="kpis">
        <div class="kpi"><strong>+10 años</strong><br/>Experiencia combinada</div>
        <div class="kpi"><strong>24/7</strong><br/>Atención y asistencia</div>
        <div class="kpi"><strong>99%</strong><br/>Cumplimiento de SLA</div>
        <div class="kpi"><strong>↓ Costos</strong><br/>Menos consumo y fallas</div>
      </div>
    </div>
  </section>

  <section id="formulario" class="contact">
    <div class="wrap">
      <div class="cta-card" style="flex-direction:column; align-items:flex-start;">
        <div>
          <h2 style="color:#fff; margin:0 0 6px 0;">Solicita una cotización</h2>
          <div style="opacity:.9">Cuéntanos de tu flotilla y te contactamos.</div>
        </div>
        <form name="contacto" method="POST" data-netlify="true" netlify-honeypot="bot-field" style="width:100%; max-width:720px; background:#fff; color:#0A2E6D; padding:16px; border-radius:12px;">
          <input type="hidden" name="form-name" value="contacto" />
          <p style="display:none"><label>No llenar: <input name="bot-field" /></label></p>
          <input type="hidden" name="plan" id="plan-input" value="" />
          <div style="display:grid; gap:12px; grid-template-columns:1fr 1fr;">
            <div style="grid-column:span 1;">
              <label>Nombre</label>
              <input required name="nombre" style="width:100%; padding:10px; border:1px solid #dfe6ee; border-radius:8px;" />
            </div>
            <div style="grid-column:span 1;">
              <label>Teléfono</label>
              <input name="telefono" style="width:100%; padding:10px; border:1px solid #dfe6ee; border-radius:8px;" />
            </div>
            <div style="grid-column:span 2;">
              <label>Correo</label>
              <input required type="email" name="correo" style="width:100%; padding:10px; border:1px solid #dfe6ee; border-radius:8px;" />
            </div>
            <div style="grid-column:span 2;">
              <label>Mensaje</label>
              <textarea required name="mensaje" rows="4" style="width:100%; padding:10px; border:1px solid #dfe6ee; border-radius:8px;"></textarea>
            </div>
          </div>
          <div style="margin-top:12px; display:flex; gap:10px; flex-wrap:wrap;">
            <button type="submit" style="background:#0A2E6D; color:#fff; border:none; padding:10px 16px; border-radius:8px; font-weight:700;">Enviar</button>
            <a href="mailto:ja219018@gmail.com?subject=Cotizaci%C3%B3n%20PowerFleet%20JG" style="background:#2ECC71; color:#083b12; padding:10px 16px; border-radius:8px; font-weight:700;">Escríbenos</a>
          </div>
          <p style="font-size:12px; color:#4B4B4B; margin-top:8px;">Puedes conectar Formspree si no usas Netlify (ver script en el HTML).</p>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="wrap" style="display:flex; align-items:center; justify-content:space-between; gap:12px; flex-wrap:wrap;">
      <div style="display:flex; align-items:center; gap:10px;">
        <img src="assets/img/logo.png" alt="PowerFleet JG" style="height:28px;" />
        <span>© 2025 PowerFleet JG. Todos los derechos reservados.</span>
      </div>
      <div style="font-size:14px;">Llantas • GPS • Mecánica • Grúa • Gestión de Flotillas</div>
    </div>
  </footer>

  <script>
    // Preseleccionar plan al pulsar "Cotizar ahora"
    document.addEventListener('DOMContentLoaded', function(){ 
      document.querySelectorAll('.btn-quote').forEach(function(btn){
        btn.addEventListener('click', function(){
          var plan = btn.getAttribute('data-plan') || '';
          var input = document.getElementById('plan-input');
          if (input) input.value = plan;
        });
      });
    });

    // OPCIONAL: Formspree (si no usas Netlify). Reemplaza XXXXXXXX y descomenta para envío por fetch:
    // var FORMSPREE_ENDPOINT = "https://formspree.io/f/XXXXXXXX";
    // var form = document.querySelector('form[name="contacto"]');
    // if (form && FORMSPREE_ENDPOINT) {
    //   form.addEventListener('submit', async function(e){
    //     e.preventDefault();
    //     var data = new FormData(form);
    //     var res = await fetch(FORMSPREE_ENDPOINT, { method:'POST', body:data, headers:{ 'Accept':'application/json' } });
    //     alert(res.ok ? '¡Gracias! En breve nos pondremos en contacto.' : 'Error al enviar, inténtalo nuevamente.');
    //     if (res.ok) form.reset();
    //   });
    // }
  </script>
</body>
</html>
