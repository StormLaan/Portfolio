<script setup lang="ts"></script>

<template>
  <div class="about-page">
    <!-- Intro / Hero Section -->
    <section class="profile-hero">
      <div class="container">
        <div class="profile-grid">
          <div class="profile-image">
            <img src="@/assets/images/photo.png" alt="Storm Laan" />
          </div>
          <div class="profile-info">
            <h1>Storm Laan</h1>
            <p class="role">Software Developer &amp; Hardware Enthusiast | Oprichter Olytech</p>
            <p class="bio">
              Praktisch ingestelde en leergierige developer met een unieke combinatie van software-
              en hardwarekennis. Met een afgeronde MBO 4-opleiding Software Development, een
              achtergrond in elektrotechniek en ruime ervaring in 3D-ontwerp en PCB-design bouw ik
              graag dingen die écht werken: van webapplicaties in Vue 3 en REST API's in Rust (Axum)
              tot zelfontworpen printplaten en eigen servers.
            </p>

            <div class="contact-chips">
              <a href="mailto:storm@olytech.nl" class="chip">✉️ storm@olytech.nl</a>
              <a href="tel:0651479557" class="chip">📞 06 51479557</a>
              <a href="https://stormlaan.nl" class="chip" target="_blank" rel="noopener">
                🌐 stormlaan.nl
              </a>
              <a
                href="https://github.com/olytech-official"
                class="chip"
                target="_blank"
                rel="noopener"
              >
                💻 GitHub
              </a>
              <a href="/docs/storm-cv.pdf" class="chip" target="_blank" rel="noopener"> 📄 CV </a>
              <span class="chip">📍 Nieuwe Niedorp</span>
              <span class="chip">🚗 Rijbewijs B</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opleiding & Werkervaring -->
    <section class="experience-section">
      <div class="container grid-2col">
        <!-- Werkervaring -->
        <div class="cv-block">
          <h2>Werk &amp; Stage Ervaring</h2>
          <div class="timeline">
            <div class="timeline-item">
              <span class="date">2024 — Opdracht</span>
              <h3>Webdeveloper — FBE Noord-Holland</h3>
              <p class="description">
                Ontwikkeling van het publieke platform
                <a href="https://telgebieden.nl/" target="_blank" rel="noopener">telgebieden.nl</a>
                en bouw van een besloten webapplicatie voor het registreren van valwild.
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">2024 — Opdracht</span>
              <h3>AI Developer — Digital Card Solutions (DCS)</h3>
              <p class="description">
                Ontwikkeling van een AI-model voor het automatisch classificeren van dieren.
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">2024</span>
              <h3>Stagiair Webdevelopment — KIKSAUS</h3>
              <p class="description">
                Ontwikkelen en onderhouden van websites met behulp van PHP, Vue 3 en SCSS.
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">Juli 2022 — 2024</span>
              <h3>Productiemedewerker Techniek — Miniot, Schagen</h3>
              <p class="description">
                Assembleren van moederborden en prepareren van motoren voor hoogwaardige
                platenspelers (bijbaan op vrije schooldagen).
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">2023</span>
              <h3>Stagiair Webdevelopment — VWE</h3>
              <p class="description">Aanpassen en stylen van website-templates in HTML en CSS.</p>
            </div>

            <div class="timeline-item">
              <span class="date">2021</span>
              <h3>
                Stagiair Metaal &amp; Techniek — CPJ Techniek &amp; Uitgeest Mechanische Industrie
              </h3>
              <p class="description">
                Bedienen van CNC-machines, zagen, ontbramen en assembleren van metalen onderdelen.
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">2018 — 2021</span>
              <h3>Krantenbezorger</h3>
              <p class="description">Zelfstandig bezorgen van ochtend- en weekendkranten.</p>
            </div>
          </div>
        </div>

        <!-- Opleidingen -->
        <div class="cv-block">
          <h2>Opleidingen</h2>
          <div class="timeline">
            <div class="timeline-item">
              <span class="date">2025 — Okt. 2026</span>
              <h3>HBO Elektrotechniek (Voltijd) — Niet afgerond</h3>
              <span class="location">Hogeschool Inholland, Alkmaar</span>
              <p class="description">
                Kennis opgedaan van elektronische componenten en het ontwerpen van printplaten
                (PCB's).
              </p>
            </div>

            <div class="timeline-item">
              <span class="date">2022 — 2025</span>
              <h3>MBO 4 Software Developer — Diploma behaald</h3>
              <span class="location">VONK (ROC Schagen)</span>
              <p class="description">
                Full-stack webontwikkeling met PHP, JavaScript, HTML, CSS en MySQL. Projectmatig
                werken met GitHub, Figma en Trello.
              </p>
              <a href="/docs/Mbo Middelbaar beroepsonderwijs.pdf" target="_blank" rel="noopener">
                Diploma &gt;
              </a>
            </div>

            <div class="timeline-item">
              <span class="date">2018 — 2022</span>
              <h3>VMBO Kader — Cum laude geslaagd</h3>
              <span class="location">Regius College, Schagen</span>
              <p class="description">
                Specialisatie Produceren, Installeren &amp; Energie. 3D-modelleren in SolidWorks en
                3D-printen van eigen ontwerpen, programmeren van een CNC-draaibank op basis van
                coördinaten en robotica.
              </p>
              <a href="/docs/Storm diploma cum laude VMBO.pdf" target="_blank" rel="noopener">
                Diploma &gt;
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Vaardigheden & Projecten -->
    <section class="skills-hobbies-section">
      <div class="container">
        <h2>Vaardigheden &amp; Projecten</h2>
        <div class="cards-grid">
          <div class="card">
            <h3>Backend, API's &amp; Web</h3>
            <p>
              Rust (Axum, JWT/refresh tokens, password hashing, WebSockets), PHP, JavaScript, Vue 3,
              HTML5, CSS3 / SCSS, MySQL en S3-storage. O.a. toegepast in het modulaire pakket
              <strong>Olybase</strong> en communicatieplatform <strong>OlyHub</strong>.
            </p>
          </div>

          <div class="card">
            <h3>PCB, Schematic &amp; Hardware</h3>
            <p>
              Zelfstandig uittekenen van elektronische schema's (o.a. USB-C hub en RP2040 game
              controller), ontwerpen en laten produceren van PCB's, custom handheld-concept en
              PC-building.
            </p>
          </div>

          <div class="card">
            <h3>3D CAD &amp; Productie</h3>
            <p>
              3D-ontwerpen in Fusion 360 en SolidWorks, 3D-printen van eigen ontwerpen en
              controllers, en ervaring met CNC-bewerking.
            </p>
          </div>

          <div class="card">
            <h3>Servers, Infra &amp; Tools</h3>
            <p>
              Beheer van eigen Ubuntu-servers, virtualisatie met Proxmox en HexOS voor het hosten
              van websites en projecten. Ervaring met Git / GitHub, Figma en Trello.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped lang="scss">
.about-page {
  color: #eeead7;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Profile Hero */
.profile-hero {
  background: #757d6f;
  padding: 50px 0;

  .profile-grid {
    display: flex;
    flex-direction: column;
    gap: 30px;
    align-items: center;

    @media (min-width: 768px) {
      flex-direction: row;
      gap: 50px;
    }
  }

  .profile-image img {
    width: 100%;
    max-width: 320px;
    height: auto;
    object-fit: cover;
    border-radius: 12px;
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);

    @media (min-width: 768px) {
      width: 320px;
    }
  }

  .profile-info {
    h1 {
      margin: 0;
      font-size: 2.2rem;
      color: #fff;
    }

    .role {
      font-size: 1.1rem;
      font-weight: 600;
      color: #eeead7;
      margin: 5px 0 15px;
    }

    .bio {
      line-height: 1.6;
      margin-bottom: 20px;
      color: #eeead7;
    }

    .contact-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;

      .chip {
        background: rgba(0, 0, 0, 0.2);
        color: #fff;
        padding: 6px 14px;
        border-radius: 20px;
        font-size: 0.85rem;
        text-decoration: none;
        transition: background 0.2s;

        &:hover {
          background: rgba(0, 0, 0, 0.35);
        }
      }
    }
  }
}

/* Experience & Education Section */
.experience-section {
  background: #1c201a;
  padding: 60px 0;

  .grid-2col {
    display: grid;
    grid-template-columns: 1fr;
    gap: 40px;

    @media (min-width: 768px) {
      grid-template-columns: 1fr 1fr;
    }
  }

  .cv-block h2 {
    color: #fff;
    font-size: 1.5rem;
    margin-bottom: 25px;
    border-bottom: 2px solid #757d6f;
    padding-bottom: 8px;
  }
}

/* Timeline Components */
.timeline {
  display: flex;
  flex-direction: column;
  gap: 24px;

  .timeline-item {
    position: relative;
    padding-left: 20px;
    border-left: 2px solid #757d6f;

    .date {
      font-size: 0.8rem;
      font-weight: 700;
      color: #b5baae;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    h3 {
      margin: 4px 0 2px;
      font-size: 1.1rem;
      color: #fff;
    }

    .location {
      display: block;
      font-size: 0.85rem;
      color: #9aa091;
      margin-bottom: 6px;
    }

    .description {
      font-size: 0.9rem;
      line-height: 1.5;
      color: #b5baae;
      margin: 0;

      a {
        color: #08c256;
        text-decoration: none;
        &:hover {
          text-decoration: underline;
        }
      }
    }
  }
}

.skills-hobbies-section {
  background: #5e6659;
  padding: 60px 0;

  h2 {
    color: #fff;
    font-size: 1.5rem;
    margin-bottom: 30px;
    text-align: center;
  }

  .cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;

    .card {
      background: rgba(0, 0, 0, 0.2);
      padding: 20px;
      border-radius: 10px;

      h3 {
        margin-top: 0;
        margin-bottom: 10px;
        font-size: 1.1rem;
        color: #fff;
      }

      p {
        margin: 0;
        font-size: 0.9rem;
        line-height: 1.5;
        color: #eeead7;
      }
    }
  }
}
</style>
