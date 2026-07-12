portfolio-jacqueline/
├── index.html          (Home)
├── vendas.html         (Página Vendas)
├── socialmedia.html    (Página Social Media)
├── design.html         (Página Design)
├── empresa1.html       (Exemplo página interna Vendas)
├── empresa2.html       (Exemplo página interna Vendas)
├── empresa-sm1.html    (Exemplo página interna Social Media)
├── empresa-sm2.html    (Exemplo página interna Social Media)
├── style.css           (Estilos completos)
├── script.js           (Interatividade)
└── img/                (Pasta para imagens)
```

---

📄 CÓDIGO COMPLETO:

1. style.css (Arquivo de estilos)

```css
/* ===== RESET E CONFIGURAÇÕES GERAIS ===== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary: #1a1a2e;
    --secondary: #16213e;
    --white: #ffffff;
    --off-white: #f8f9fa;
    --gray: #6c757d;
    --light-gray: #e9ecef;
    --red: #dc3545;
    --blue: #0d6efd;
    --yellow: #ffc107;
    --shadow: 0 4px 20px rgba(0,0,0,0.1);
    --transition: all 0.3s ease;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: var(--off-white);
    color: var(--primary);
    line-height: 1.6;
}

a {
    text-decoration: none;
    color: inherit;
}

ul {
    list-style: none;
}

img {
    max-width: 100%;
    display: block;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

.btn {
    display: inline-block;
    padding: 12px 30px;
    border-radius: 30px;
    font-weight: 600;
    transition: var(--transition);
    cursor: pointer;
    border: none;
    font-size: 1rem;
}

.btn-primary {
    background: var(--primary);
    color: var(--white);
}

.btn-primary:hover {
    background: var(--secondary);
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

.btn-red {
    background: var(--red);
    color: var(--white);
}
.btn-red:hover {
    background: #c82333;
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

.btn-blue {
    background: var(--blue);
    color: var(--white);
}
.btn-blue:hover {
    background: #0b5ed7;
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

.btn-yellow {
    background: var(--yellow);
    color: var(--primary);
}
.btn-yellow:hover {
    background: #e0a800;
    transform: translateY(-2px);
    box-shadow: var(--shadow);
}

/* ===== HEADER / NAVEGAÇÃO ===== */
header {
    background: var(--white);
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 1000;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 20px;
    max-width: 1200px;
    margin: 0 auto;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary);
}

.logo span {
    color: var(--red);
}

.nav-links {
    display: flex;
    gap: 30px;
}

.nav-links a {
    font-weight: 500;
    transition: var(--transition);
    padding: 5px 0;
    border-bottom: 3px solid transparent;
}

.nav-links a:hover,
.nav-links a.active {
    border-bottom-color: var(--red);
}

.nav-links a.active-red {
    border-bottom-color: var(--red);
}
.nav-links a.active-blue {
    border-bottom-color: var(--blue);
}
.nav-links a.active-yellow {
    border-bottom-color: var(--yellow);
}

.hamburger {
    display: none;
    flex-direction: column;
    cursor: pointer;
    gap: 5px;
}

.hamburger span {
    width: 28px;
    height: 3px;
    background: var(--primary);
    border-radius: 3px;
    transition: var(--transition);
}

/* ===== HERO / HOME ===== */
.hero {
    padding: 140px 20px 80px;
    text-align: center;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: var(--white);
}

.hero h1 {
    font-size: 3.5rem;
    font-weight: 700;
    margin-bottom: 10px;
}

.hero h1 span {
    background: linear-gradient(90deg, var(--red), var(--yellow));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero p {
    font-size: 1.2rem;
    opacity: 0.8;
    max-width: 600px;
    margin: 20px auto;
}

/* ===== SEÇÃO ÁREAS (HOME) ===== */
.areas {
    padding: 80px 20px;
}

.areas h2 {
    text-align: center;
    font-size: 2.5rem;
    margin-bottom: 50px;
}

.areas-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
}

.area-card {
    background: var(--white);
    border-radius: 20px;
    padding: 40px 30px;
    text-align: center;
    box-shadow: var(--shadow);
    transition: var(--transition);
    cursor: pointer;
}

.area-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 8px 30px rgba(0,0,0,0.15);
}

.area-card .icon {
    font-size: 3rem;
    margin-bottom: 15px;
}

.area-card h3 {
    font-size: 1.5rem;
    margin-bottom: 10px;
}

.area-card p {
    color: var(--gray);
    margin-bottom: 20px;
}

.area-card .btn {
    width: 100%;
}

.card-red .btn {
    background: var(--red);
    color: var(--white);
}
.card-red .btn:hover {
    background: #c82333;
}

.card-blue .btn {
    background: var(--blue);
    color: var(--white);
}
.card-blue .btn:hover {
    background: #0b5ed7;
}

.card-yellow .btn {
    background: var(--yellow);
    color: var(--primary);
}
.card-yellow .btn:hover {
    background: #e0a800;
}

/* ===== SEÇÃO SOBRE (HOME) ===== */
.sobre {
    padding: 80px 20px;
    background: var(--white);
}

.sobre-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.sobre-img {
    background: var(--light-gray);
    border-radius: 20px;
    height: 400px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    color: var(--gray);
}

.sobre-content h2 {
    font-size: 2.5rem;
    margin-bottom: 20px;
}

.sobre-content p {
    color: var(--gray);
    margin-bottom: 20px;
    font-size: 1.1rem;
}

/* ===== PÁGINAS INTERNAS ===== */
.page-header {
    padding: 120px 20px 60px;
    text-align: center;
    color: var(--white);
}

.page-header h1 {
    font-size: 3rem;
    font-weight: 700;
}

.page-header p {
    font-size: 1.2rem;
    opacity: 0.9;
    max-width: 600px;
    margin: 10px auto;
}

.header-red { background: linear-gradient(135deg, #dc3545, #a71d2a); }
.header-blue { background: linear-gradient(135deg, #0d6efd, #0a58ca); }
.header-yellow { background: linear-gradient(135deg, #ffc107, #d39e00); }

/* ===== PROJETOS / EMPRESAS ===== */
.projetos {
    padding: 60px 20px;
}

.projetos h2 {
    text-align: center;
    font-size: 2rem;
    margin-bottom: 40px;
}

.projetos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.projeto-card {
    background: var(--white);
    border-radius: 15px;
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: var(--transition);
}

.projeto-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 30px rgba(0,0,0,0.15);
}

.projeto-card .img-placeholder {
    height: 200px;
    background: var(--light-gray);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--gray);
    font-size: 0.9rem;
}

.projeto-card .info {
    padding: 20px;
}

.projeto-card .info h3 {
    font-size: 1.2rem;
    margin-bottom: 5px;
}

.projeto-card .info p {
    color: var(--gray);
    margin-bottom: 15px;
}

/* ===== GALERIA DESIGN ===== */
.galeria-filtros {
    display: flex;
    gap: 15px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 40px;
}

.galeria-filtros button {
    padding: 10px 25px;
    border: 2px solid var(--primary);
    background: transparent;
    border-radius: 30px;
    cursor: pointer;
    font-weight: 600;
    transition: var(--transition);
}

.galeria-filtros button:hover,
.galeria-filtros button.active {
    background: var(--primary);
    color: var(--white);
}

.galeria-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.galeria-item {
    background: var(--white);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: var(--transition);
    cursor: pointer;
}

.galeria-item:hover {
    transform: scale(1.02);
}

.galeria-item .img-placeholder {
    height: 200px;
    background: var(--light-gray);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--gray);
}

.galeria-item .info {
    padding: 15px;
}

.galeria-item .info h4 {
    font-size: 1rem;
}

/* ===== PÁGINA INTERNA EMPRESA ===== */
.empresa-detalhe {
    padding: 100px 20px 60px;
}

.empresa-detalhe .container {
    max-width: 800px;
    margin: 0 auto;
}

.empresa-detalhe .img-destaque {
    height: 350px;
    background: var(--light-gray);
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--gray);
    margin-bottom: 30px;
}

.empresa-detalhe h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

.empresa-detalhe .subtitulo {
    color: var(--gray);
    font-size: 1.1rem;
    margin-bottom: 30px;
}

.empresa-detalhe h2 {
    font-size: 1.5rem;
    margin: 30px 0 15px;
}

.empresa-detalhe p {
    color: var(--gray);
    margin-bottom: 15px;
    font-size: 1.05rem;
}

.empresa-detalhe ul {
    list-style: disc;
    padding-left: 20px;
    margin-bottom: 20px;
}

.empresa-detalhe ul li {
    color: var(--gray);
    margin-bottom: 8px;
}

/* ===== CONTATO ===== */
.contato {
    padding: 80px 20px;
    background: var(--white);
}

.contato-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
}

.contato-info h2 {
    font-size: 2.5rem;
    margin-bottom: 20px;
}

.contato-info p {
    color: var(--gray);
    font-size: 1.1rem;
    margin-bottom: 30px;
}

.contato-info .social-links {
    display: flex;
    gap: 20px;
    margin-top: 20px;
}

.contato-info .social-links a {
    display: inline-block;
    padding: 12px 25px;
    border-radius: 30px;
    background: var(--primary);
    color: var(--white);
    font-weight: 500;
    transition: var(--transition);
}

.contato-info .social-links a:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow);
}

.contato-form input,
.contato-form textarea {
    width: 100%;
    padding: 15px;
    border: 2px solid var(--light-gray);
    border-radius: 10px;
    margin-bottom: 15px;
    font-size: 1rem;
    font-family: inherit;
    transition: var(--transition);
}

.contato-form input:focus,
.contato-form textarea:focus {
    border-color: var(--primary);
    outline: none;
}

.contato-form textarea {
    height: 150px;
    resize: vertical;
}

/* ===== RODAPÉ ===== */
footer {
    background: var(--primary);
    color: var(--white);
    padding: 60px 20px 30px;
}

footer .footer-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 40px;
    max-width: 1200px;
    margin: 0 auto;
}

footer h4 {
    font-size: 1.2rem;
    margin-bottom: 15px;
}

footer p,
footer a {
    color: rgba(255,255,255,0.7);
    transition: var(--transition);
}

footer a:hover {
    color: var(--white);
}

footer .footer-links li {
    margin-bottom: 10px;
}

footer .footer-bottom {
    text-align: center;
    padding-top: 30px;
    margin-top: 30px;
    border-top: 1px solid rgba(255,255,255,0.1);
    color: rgba(255,255,255,0.5);
    font-size: 0.9rem;
}

/* ===== RESPONSIVO ===== */
@media (max-width: 768px) {
    .hamburger {
        display: flex;
    }

    .nav-links {
        display: none;
        flex-direction: column;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        background: var(--white);
        padding: 20px;
        box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        gap: 15px;
    }

    .nav-links.open {
        display: flex;
    }

    .hero h1 {
        font-size: 2.2rem;
    }

    .sobre-grid,
    .contato-grid {
        grid-template-columns: 1fr;
    }

    .sobre-img {
        height: 250px;
    }

    .page-header h1 {
        font-size: 2rem;
    }

    .areas-grid {
        grid-template-columns: 1fr;
    }

    .projetos-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 480px) {
    .hero h1 {
        font-size: 1.8rem;
    }

    .hero {
        padding: 120px 15px 60px;
    }

    .container {
        padding: 0 15px;
    }
}
```

---

2. index.html (Página Home)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Portfólio Jacqueline Barbosa 2026</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <!-- ===== HEADER ===== -->
    <header>
        <nav>
            <div class="logo">Jacqueline <span>Barbosa</span></div>
            <ul class="nav-links">
                <li><a href="index.html" class="active active-red">Home</a></li>
                <li><a href="vendas.html">Vendas</a></li>
                <li><a href="socialmedia.html">Social Media</a></li>
                <li><a href="design.html">Design</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <!-- ===== HERO ===== -->
    <section class="hero">
        <div class="container">
            <h1>Portfólio <span>Jacqueline Barbosa</span> 2026</h1>
            <p>Conheça minha trajetória em Vendas, Social Media e Design. Estratégia, criatividade e resultados.</p>
            <a href="#areas" class="btn btn-primary">Conheça meu trabalho</a>
        </div>
    </section>

    <!-- ===== ÁREAS ===== -->
    <section class="areas" id="areas">
        <div class="container">
            <h2>Escolha uma área</h2>
            <div class="areas-grid">
                <!-- Vendas -->
                <div class="area-card card-yellow">
                    <div class="icon">📈</div>
                    <h3>Vendas</h3>
                    <p>Experiência comercial, processos e resultados.</p>
                    <a href="vendas.html" class="btn">Ver trabalhos</a>
                </div>
                <!-- Social Media -->
                <div class="area-card card-blue">
                    <div class="icon">📱</div>
                    <h3>Social Media</h3>
                    <p>Conteúdo, planejamento e presença digital.</p>
                    <a href="socialmedia.html" class="btn">Ver trabalhos</a>
                </div>
                <!-- Design -->
                <div class="area-card card-red">
                    <div class="icon">🎨</div>
                    <h3>Design</h3>
                    <p>Identidade visual, logotipos e materiais gráficos.</p>
                    <a href="design.html" class="btn">Ver trabalhos</a>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== SOBRE ===== -->
    <section class="sobre">
        <div class="container">
            <div class="sobre-grid">
                <div class="sobre-img">
                    [SUA FOTO AQUI]
                </div>
                <div class="sobre-content">
                    <h2>Sobre mim</h2>
                    <p>
                        <strong>Exemplo:</strong> Sou Jacqueline Barbosa, profissional com experiência em
                        Vendas, Social Media e Design. Aqui você encontra meus projetos, trajetória
                        e a forma como trabalho.
                    </p>
                    <p>
                        <strong>Propósito do portfólio:</strong> Mostrar como diferentes áreas da comunicação
                        se conectam para gerar resultados.
                    </p>
                    <a href="#contato" class="btn btn-primary">Saiba mais</a>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== CONTATO ===== -->
    <section class="contato" id="contato">
        <div class="container">
            <div class="contato-grid">
                <div class="contato-info">
                    <h2>Contato</h2>
                    <p>Entre em contato para conhecer mais sobre meu trabalho.</p>
                    <div class="social-links">
                        <a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a>
                        <a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a>
                    </div>
                </div>
                <form class="contato-form" action="#" method="POST">
                    <input type="text" placeholder="Seu nome" required />
                    <input type="email" placeholder="Seu e-mail" required />
                    <input type="text" placeholder="Assunto" />
                    <textarea placeholder="Sua mensagem..."></textarea>
                    <button type="submit" class="btn btn-primary">Enviar mensagem</button>
                </form>
            </div>
        </div>
    </section>

    <!-- ===== RODAPÉ ===== -->
    <footer>
        <div class="footer-grid">
            <div>
                <h4>Jacqueline Barbosa</h4>
                <p>Portfólio 2026</p>
            </div>
            <div>
                <h4>Redes Sociais</h4>
                <ul class="footer-links">
                    <li><a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a></li>
                    <li><a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a></li>
                </ul>
            </div>
            <div>
                <h4>Navegação</h4>
                <ul class="footer-links">
                    <li><a href="index.html">Home</a></li>
                    <li><a href="vendas.html">Vendas</a></li>
                    <li><a href="socialmedia.html">Social Media</a></li>
                    <li><a href="design.html">Design</a></li>
                </ul>
            </div>
            <div>
                <h4>Contato</h4>
                <p>Jacquelineporto06@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Jacqueline Barbosa. Todos os direitos reservados.
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

3. vendas.html (Página Vendas)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vendas | Jacqueline Barbosa</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <header>
        <nav>
            <div class="logo">Jacqueline <span>Barbosa</span></div>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="vendas.html" class="active active-yellow">Vendas</a></li>
                <li><a href="socialmedia.html">Social Media</a></li>
                <li><a href="design.html">Design</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <section class="page-header header-yellow">
        <div class="container">
            <h1>Vendas</h1>
            <p>Como eu faço esse trabalho e qual sua importância.</p>
            <a href="#projetos" class="btn btn-primary">Veja aqui meus trabalhos</a>
        </div>
    </section>

    <section class="projetos" id="projetos">
        <div class="container">
            <h2>Empresas em que atuei</h2>
            <div class="projetos-grid">
                <!-- Empresa 1 -->
                <div class="projeto-card">
                    <div class="img-placeholder">[Logo/Imagem Empresa 1]</div>
                    <div class="info">
                        <h3>Empresa 1</h3>
                        <p>Descrição resumida da experiência.</p>
                        <a href="empresa1.html" class="btn btn-yellow">Ver mais</a>
                    </div>
                </div>
                <!-- Empresa 2 -->
                <div class="projeto-card">
                    <div class="img-placeholder">[Logo/Imagem Empresa 2]</div>
                    <div class="info">
                        <h3>Empresa 2</h3>
                        <p>Descrição resumida da experiência.</p>
                        <a href="empresa2.html" class="btn btn-yellow">Ver mais</a>
                    </div>
                </div>
                <!-- Adicione mais empresas aqui -->
            </div>
        </div>
    </section>

    <!-- ===== CONTATO ===== -->
    <section class="contato" id="contato">
        <div class="container">
            <div class="contato-grid">
                <div class="contato-info">
                    <h2>Contato</h2>
                    <p>Entre em contato para conhecer mais sobre meu trabalho.</p>
                    <div class="social-links">
                        <a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a>
                        <a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a>
                    </div>
                </div>
                <form class="contato-form" action="#" method="POST">
                    <input type="text" placeholder="Seu nome" required />
                    <input type="email" placeholder="Seu e-mail" required />
                    <input type="text" placeholder="Assunto" />
                    <textarea placeholder="Sua mensagem..."></textarea>
                    <button type="submit" class="btn btn-primary">Enviar mensagem</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-grid">
            <div>
                <h4>Jacqueline Barbosa</h4>
                <p>Portfólio 2026</p>
            </div>
            <div>
                <h4>Redes Sociais</h4>
                <ul class="footer-links">
                    <li><a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a></li>
                    <li><a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a></li>
                </ul>
            </div>
            <div>
                <h4>Navegação</h4>
                <ul class="footer-links">
                    <li><a href="index.html">Home</a></li>
                    <li><a href="vendas.html">Vendas</a></li>
                    <li><a href="socialmedia.html">Social Media</a></li>
                    <li><a href="design.html">Design</a></li>
                </ul>
            </div>
            <div>
                <h4>Contato</h4>
                <p>Jacquelineporto06@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Jacqueline Barbosa. Todos os direitos reservados.
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

4. socialmedia.html (Página Social Media)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Social Media | Jacqueline Barbosa</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <header>
        <nav>
            <div class="logo">Jacqueline <span>Barbosa</span></div>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="vendas.html">Vendas</a></li>
                <li><a href="socialmedia.html" class="active active-blue">Social Media</a></li>
                <li><a href="design.html">Design</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <section class="page-header header-blue">
        <div class="container">
            <h1>Social Media</h1>
            <p>Como eu faço esse trabalho e qual sua importância.</p>
            <a href="#projetos" class="btn btn-primary">Veja aqui meus trabalhos</a>
        </div>
    </section>

    <section class="projetos" id="projetos">
        <div class="container">
            <h2>Projetos desenvolvidos</h2>
            <div class="projetos-grid">
                <!-- Empresa SM 1 -->
                <div class="projeto-card">
                    <div class="img-placeholder">[Imagem Projeto SM 1]</div>
                    <div class="info">
                        <h3>Empresa 1 - Social Media</h3>
                        <p>Descrição resumida do projeto.</p>
                        <a href="empresa-sm1.html" class="btn btn-blue">Ver mais</a>
                    </div>
                </div>
                <!-- Empresa SM 2 -->
                <div class="projeto-card">
                    <div class="img-placeholder">[Imagem Projeto SM 2]</div>
                    <div class="info">
                        <h3>Empresa 2 - Social Media</h3>
                        <p>Descrição resumida do projeto.</p>
                        <a href="empresa-sm2.html" class="btn btn-blue">Ver mais</a>
                    </div>
                </div>
                <!-- Empresa SM 3 -->
                <div class="projeto-card">
                    <div class="img-placeholder">[Imagem Projeto SM 3]</div>
                    <div class="info">
                        <h3>Empresa 3 - Social Media</h3>
                        <p>Descrição resumida do projeto.</p>
                        <a href="empresa-sm3.html" class="btn btn-blue">Ver mais</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== CONTATO ===== -->
    <section class="contato" id="contato">
        <div class="container">
            <div class="contato-grid">
                <div class="contato-info">
                    <h2>Contato</h2>
                    <p>Entre em contato para conhecer mais sobre meu trabalho.</p>
                    <div class="social-links">
                        <a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a>
                        <a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a>
                    </div>
                </div>
                <form class="contato-form" action="#" method="POST">
                    <input type="text" placeholder="Seu nome" required />
                    <input type="email" placeholder="Seu e-mail" required />
                    <input type="text" placeholder="Assunto" />
                    <textarea placeholder="Sua mensagem..."></textarea>
                    <button type="submit" class="btn btn-primary">Enviar mensagem</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-grid">
            <div>
                <h4>Jacqueline Barbosa</h4>
                <p>Portfólio 2026</p>
            </div>
            <div>
                <h4>Redes Sociais</h4>
                <ul class="footer-links">
                    <li><a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a></li>
                    <li><a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a></li>
                </ul>
            </div>
            <div>
                <h4>Navegação</h4>
                <ul class="footer-links">
                    <li><a href="index.html">Home</a></li>
                    <li><a href="vendas.html">Vendas</a></li>
                    <li><a href="socialmedia.html">Social Media</a></li>
                    <li><a href="design.html">Design</a></li>
                </ul>
            </div>
            <div>
                <h4>Contato</h4>
                <p>Jacquelineporto06@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Jacqueline Barbosa. Todos os direitos reservados.
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

5. design.html (Página Design com Galeria)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Design | Jacqueline Barbosa</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <header>
        <nav>
            <div class="logo">Jacqueline <span>Barbosa</span></div>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="vendas.html">Vendas</a></li>
                <li><a href="socialmedia.html">Social Media</a></li>
                <li><a href="design.html" class="active active-red">Design</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <section class="page-header header-red">
        <div class="container">
            <h1>Design</h1>
            <p>Como eu faço esse trabalho e qual sua importância.</p>
            <a href="#galeria" class="btn btn-primary">Veja aqui meus trabalhos</a>
        </div>
    </section>

    <section class="projetos" id="galeria">
        <div class="container">
            <h2>Categorias / Peças</h2>
            
            <div class="galeria-filtros">
                <button class="active" data-filter="todos">Todos</button>
                <button data-filter="logotipos">Logotipos</button>
                <button data-filter="identidade">Identidade Visual</button>
                <button data-filter="cartoes">Cartões de Visita</button>
                <button data-filter="graficos">Materiais Gráficos</button>
                <button data-filter="outros">Outros</button>
            </div>

            <div class="galeria-grid">
                <!-- Item 1 -->
                <div class="galeria-item" data-categoria="logotipos">
                    <div class="img-placeholder">[Logo 1]</div>
                    <div class="info"><h4>Projeto 1 - Logotipo</h4></div>
                </div>
                <!-- Item 2 -->
                <div class="galeria-item" data-categoria="identidade">
                    <div class="img-placeholder">[Identidade 1]</div>
                    <div class="info"><h4>Projeto 2 - Identidade Visual</h4></div>
                </div>
                <!-- Item 3 -->
                <div class="galeria-item" data-categoria="cartoes">
                    <div class="img-placeholder">[Cartão 1]</div>
                    <div class="info"><h4>Projeto 3 - Cartão de Visita</h4></div>
                </div>
                <!-- Item 4 -->
                <div class="galeria-item" data-categoria="graficos">
                    <div class="img-placeholder">[Gráfico 1]</div>
                    <div class="info"><h4>Projeto 4 - Material Gráfico</h4></div>
                </div>
                <!-- Adicione mais itens aqui -->
            </div>
        </div>
    </section>

    <!-- ===== CONTATO ===== -->
    <section class="contato" id="contato">
        <div class="container">
            <div class="contato-grid">
                <div class="contato-info">
                    <h2>Contato</h2>
                    <p>Entre em contato para conhecer mais sobre meu trabalho.</p>
                    <div class="social-links">
                        <a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a>
                        <a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a>
                    </div>
                </div>
                <form class="contato-form" action="#" method="POST">
                    <input type="text" placeholder="Seu nome" required />
                    <input type="email" placeholder="Seu e-mail" required />
                    <input type="text" placeholder="Assunto" />
                    <textarea placeholder="Sua mensagem..."></textarea>
                    <button type="submit" class="btn btn-primary">Enviar mensagem</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-grid">
            <div>
                <h4>Jacqueline Barbosa</h4>
                <p>Portfólio 2026</p>
            </div>
            <div>
                <h4>Redes Sociais</h4>
                <ul class="footer-links">
                    <li><a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a></li>
                    <li><a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a></li>
                </ul>
            </div>
            <div>
                <h4>Navegação</h4>
                <ul class="footer-links">
                    <li><a href="index.html">Home</a></li>
                    <li><a href="vendas.html">Vendas</a></li>
                    <li><a href="socialmedia.html">Social Media</a></li>
                    <li><a href="design.html">Design</a></li>
                </ul>
            </div>
            <div>
                <h4>Contato</h4>
                <p>Jacquelineporto06@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Jacqueline Barbosa. Todos os direitos reservados.
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

6. empresa1.html (Exemplo página interna Vendas)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Empresa 1 | Jacqueline Barbosa</title>
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <header>
        <nav>
            <div class="logo">Jacqueline <span>Barbosa</span></div>
            <ul class="nav-links">
                <li><a href="index.html">Home</a></li>
                <li><a href="vendas.html" class="active active-yellow">Vendas</a></li>
                <li><a href="socialmedia.html">Social Media</a></li>
                <li><a href="design.html">Design</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <section class="empresa-detalhe">
        <div class="container">
            <div class="img-destaque">[Imagem principal da empresa]</div>
            <h1>Empresa 1</h1>
            <p class="subtitulo">Cargo / Período: [Ex: Analista de Vendas - 2023 a 2024]</p>

            <h2>Contexto da experiência</h2>
            <p>[Descreva aqui o contexto da empresa, o mercado em que atua, etc.]</p>

            <h2>Atividades realizadas</h2>
            <ul>
                <li>[Atividade 1]</li>
                <li>[Atividade 2]</li>
                <li>[Atividade 3]</li>
            </ul>

            <h2>Minha atuação</h2>
            <p>[Descreva seu papel específico na empresa.]</p>

            <h2>Processos utilizados</h2>
            <p>[Explique os métodos e ferramentas que você usou.]</p>

            <h2>Resultados e aprendizados</h2>
            <p>[Compartilhe os principais resultados e o que você aprendeu.]</p>

            <a href="vendas.html" class="btn btn-yellow" style="margin-top:20px;">← Voltar para Vendas</a>
        </div>
    </section>

    <footer>
        <div class="footer-grid">
            <div>
                <h4>Jacqueline Barbosa</h4>
                <p>Portfólio 2026</p>
            </div>
            <div>
                <h4>Redes Sociais</h4>
                <ul class="footer-links">
                    <li><a href="https://www.linkedin.com/in/jacquelinebarbosaa" target="_blank">LinkedIn</a></li>
                    <li><a href="https://www.instagram.com/tudocomunica8" target="_blank">Instagram</a></li>
                </ul>
            </div>
            <div>
                <h4>Navegação</h4>
                <ul class="footer-links">
                    <li><a href="index.html">Home</a></li>
                    <li><a href="vendas.html">Vendas</a></li>
                    <li><a href="socialmedia.html">Social Media</a></li>
                    <li><a href="design.html">Design</a></li>
                </ul>
            </div>
            <div>
                <h4>Contato</h4>
                <p>Jacquelineporto06@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Jacqueline Barbosa. Todos os direitos reservados.
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

7. script.js (Interatividade)

```javascript
// ===== MENU HAMBURGUER =====
function toggleMenu() {
    const nav = document.querySelector('.nav-links');
    nav.classList.toggle('open');
}

// Fecha o menu ao clicar em um link (mobile)
document.querySelectorAll('.nav-links a').forEach(link => {
    link.addEventListener('click', () => {
        document.querySelector('.nav-links').classList.remove('open');
    });
});

// ===== FILTROS DA GALERIA (Design) =====
document.addEventListener('DOMContentLoaded', function() {
    const filtros = document.querySelectorAll('.galeria-filtros button');
    const itens = document.querySelectorAll('.galeria-item');

    if (filtros.length > 0) {
        filtros.forEach(botao => {
            botao.addEventListener('click', function() {
                // Remove active de todos
                filtros.forEach(b => b.classList.remove('active'));
                this.classList.add('active');

                const filtro = this.dataset.filter;

                itens.forEach(item => {
                    if (filtro === 'todos' || item.dataset.categoria === filtro) {
                        item.style.display = 'block';
                    } else {
                        item.style.display = 'none';
                    }
                });
            });
        });
    }
});

// ===== SCROLL SUAVE PARA LINKS INTERNOS =====
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function(e) {
        const href = this.getAttribute('href');
        if (href !== '#') {
            e.preventDefault();
            const target = document.querySelector(href);
            if (target) {
                target.scrollIntoView({ behavior: 'smooth' });
            }
        }
    });
});

// ===== ANIMAÇÃO DE ENTRADA (opcional) =====
const observerOptions = {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
};

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = '1';
            entry.target.style.transform = 'translateY(0)';
        }
    });
}, observerOptions);

document.querySelectorAll('.area-card, .projeto-card, .galeria-item').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(30px)';
    el.style.transition = 'all 0.6s ease';
    observer.observe(el);
});
```

---

📝 COMO EDITAR OS TEXTOS E IMAGENS:

Textos:

Abra cada arquivo .html e procure pelos textos entre colchetes [ ] ou as tags <p> e <h1>.

Exemplo:

```html
<p>[Descreva aqui o contexto da empresa]</p>
```

Substitua pelo seu texto.

---

Imagens:

1. Crie uma pasta chamada img/ na mesma pasta dos arquivos
2. Coloque suas imagens lá
3. Substitua os placeholders:

Antes:

```html
<div class="img-placeholder">[Logo Empresa 1]</div>
```

Depois:

```html
<img src="img/empresa1-logo.jpg" alt="Logo Empresa 1" />
```
