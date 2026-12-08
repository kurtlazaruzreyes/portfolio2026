<script setup lang="ts">
import { ref, computed } from 'vue';
import {
  DeLinkedinOriginal,
  AkGithubFill,
  DeGitlabOriginal,
  CoBrandGmail,
  CaEducation,
  HeFilledJobStatusLevel,
} from '@kalimahapps/vue-icons';

const isNavOpen = ref(false);

const experiences = [
  {
    company: 'Dashur AI',
    position: 'Frontend Web Developer',
    duration: '2026 (2 years)',
    description: [
      'Developed and maintained frontend features for startup web applications',
      'Implemented responsive, accessible user interfaces across devices and screen sizes',
      'Integrated frontend components with backend APIs',
      'Collaborated with cross-functional teams to deliver web applications',
      'Participated in code reviews and debugging processes to ensure code quality',
    ],
  },
  {
    company: 'Information Technology Services (ITS) - Systems Plus Computer College Caloocan',
    position: 'Tech Support Intern',
    duration: '2025 (3 months)',
    description: [
      'Configured and maintained network infrastructure including LAN cable setup and server installations',
      'Diagnosed and resolved hardware issues for computers and printers, ensuring minimal operational downtime',
      'Performed software installations and system maintenance across multiple computer labs',
      'Provided technical troubleshooting and IT support to students and faculty members',
    ],
  },
];

const projects = [
  {
    name: 'Akasya Apps',
    url: 'https://akasyaapps.com',
    logo: '/assets/AKASYA.png',
    description: 'Web application platform',
  },
  {
    name: 'AAA Printing',
    url: 'https://aaaprinting.co',
    logo: '/assets/AAA.png',
    description: 'Printing services platform',
  },
  {
    name: 'Yamete App',
    url: 'https://yameteapp.org',
    logo: '/assets/YAMETE.png',
    description: 'Nighttime app blocker',
  },
  {
    name: 'Hatarakitai',
    url: 'https://hatarakitai.com',
    logo: '/assets/HATARAKITAI.png',
    description: 'On-demand services marketplace',
  },
  {
    name: 'GPOS',
    url: 'https://gpos.akasyaapps.com/',
    logo: '/assets/GPOS.png',
    description: 'Point of sale system',
  },
  {
    name: 'BOMX',
    url: 'https://bomx-rangsit.vercel.app/',
    logo: '/assets/BOMX.png',
    description: 'Business management platform',
  },
];

const skills = {
  programmingLanguages: [
    { name: 'React.js', category: 'Frontend' },
    { name: 'JavaScript', category: 'Frontend' },
    { name: 'TypeScript', category: 'Frontend' },
    { name: 'Vue.js', category: 'Frontend' },
    { name: 'Next.js', category: 'Frontend' },
    { name: 'Python', category: 'Backend' },
    { name: 'Django', category: 'Backend' },
    { name: 'MongoDB', category: 'Database' },
  ],
  coreCompetencies: [
    'Frontend Web Development',
    'RESTful API Integration',
    'Responsive UI Implementation',
    'Version Control & Collaboration',
    'Code Debugging & Troubleshooting',
  ],
};

const frontendSkills = computed(() =>
  skills.programmingLanguages.filter((s) => s.category === 'Frontend')
);

const backendSkills = computed(() =>
  skills.programmingLanguages.filter((s) => s.category === 'Backend' || s.category === 'Database')
);

function handleImageError(event: Event, name: string) {
  const img = event.target as HTMLImageElement;
  const fallbackSvg = `data:image/svg+xml;utf8,${encodeURIComponent(
    `<svg xmlns="http://w3.org" viewBox="0 0 100 100">
      <rect fill="#12121a" width="100" height="100"/>
      <text x="50" y="55" font-size="24" font-family="sans-serif" text-anchor="middle" fill="#8b5cf6">${name.charAt(0)}</text>
    </svg>`
  )}`;
  img.onerror = null;
  img.src = fallbackSvg;
}
</script>

<template>
  <!-- ============ HEADER ============ -->
  <header class="site-header">
    <a class="brand" href="#home">KURT LAZARUZ REYES</a>

    <button
      class="nav-toggle"
      type="button"
      :aria-expanded="isNavOpen"
      aria-controls="site-nav"
      aria-label="Toggle menu"
      @click="isNavOpen = !isNavOpen"
    >
      ✳
    </button>

    <nav id="site-nav" class="site-nav" :class="{ 'is-open': isNavOpen }" aria-label="Main">
      <a href="#about" @click="isNavOpen = false">About</a>
      <a href="#experience" @click="isNavOpen = false">Experience</a>
      <a href="#projects" @click="isNavOpen = false">Projects</a>
      <a href="#contacts" @click="isNavOpen = false">Contacts</a>
    </nav>
  </header>

  <main>
    <!-- ============ HOME / HERO ============ -->
    <section id="home" class="hero">
      <p class="hero__greeting">Hi, I'm</p>

      <h1 class="hero__title" aria-label="Kurt Lazaruz Reyes">
        <span class="hero__line" aria-hidden="true">KURT</span>
        <span class="hero__line hero__line--small" aria-hidden="true">LAZARUZ REYES</span>
      </h1>

      <div class="sticker sticker--avatar" data-depth="0.6">
        <div class="avatar-container">
          <img class="avatar-base" src="/assets/header-profile.jpg" alt="Kurt Lazaruz Profile Picture" />
        </div>
        <svg class="pixel-heart" viewBox="0 0 7 6" shape-rendering="crispEdges" aria-hidden="true">
          <path fill="#ff3b4e" d="M1 0h2v1H1zM4 0h2v1H4zM0 1h7v2H0zM1 3h5v1H1zM2 4h3v1H2zM3 5h1v1H3z" />
        </svg>
      </div>

      <a class="sticker sticker--mail" href="mailto:kurtlazaruzreyes@gmail.com" data-depth="1.1" aria-label="Email Kurt">
        <svg viewBox="0 0 16 12" shape-rendering="crispEdges" aria-hidden="true">
          <rect x="0.5" y="0.5" width="15" height="11" fill="#f7e2b5" stroke="#111" />
          <path d="M1 1l7 5 7-5" fill="none" stroke="#111" />
          <path fill="#ff7a93" d="M6 2h1v1H6zM9 2h1v1H9zM5 3h6v1H5zM6 4h4v1H6zM7 5h2v1H7z" />
        </svg>
      </a>

      <div class="sticky-note" data-depth="0.4">
        <p>Full Stack Web Developer</p>
      </div>

      <div class="hero__actions">
        <a class="btn" href="/assets/Kurt-Lazaruz-Reyes-CV.pdf" download>Download CV</a>
        <a class="btn btn--primary" href="#contacts">Contact Me!</a>
      </div>

      <div class="socials-container">
        <ul class="socials" aria-label="Social links">
          <li>
            <a href="https://www.linkedin.com/in/kurt-lazaruz-reyes-195432349/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
              <DeLinkedinOriginal />
            </a>
          </li>
          <li>
            <a href="https://github.com/kurtlazaruzreyes" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
              <AkGithubFill />
            </a>
          </li>
          <li>
            <a href="https://gitlab.com" target="_blank" rel="noopener noreferrer" aria-label="GitLab">
              <DeGitlabOriginal />
            </a>
          </li>
        </ul>

        <a class="sticker sticker--mail sticker--mail-mobile" href="mailto:kurtlazaruzreyes@gmail.com" aria-label="Email Kurt">
          <svg viewBox="0 0 16 12" shape-rendering="crispEdges" aria-hidden="true">
            <rect x="0.5" y="0.5" width="15" height="11" fill="#f7e2b5" stroke="#111" />
            <path d="M1 1l7 5 7-5" fill="none" stroke="#111" />
            <path fill="#ff7a93" d="M6 2h1v1H6zM9 2h1v1H9zM5 3h6v1H5zM6 4h4v1H6zM7 5h2v1H7z" />
          </svg>
        </a>
      </div>
    </section>

    <!-- ============ ABOUT ============ -->
    <section id="about" class="section">
      <header class="section__head">
        <p class="section__kicker">Get to know me</p>
        <h2 class="section__title">About Lazaruz</h2>
      </header>

      <div class="about">
        <img class="about__photo" src="/assets/about-profile.jpg" alt="Profile Picture" />

        <div class="about__cards">
          <article class="card">
            <HeFilledJobStatusLevel class="card__icon" />
            <h3>Experience</h3>
            <p>Dashur AI<br />2 years of experience<br />Full Stack Web Developer</p>
          </article>

          <article class="card">
            <CaEducation class="card__icon" />
            <h3>Education</h3>
            <p>Bachelor of Science in Information Technology<br />SPCC - Caloocan (2025)</p>
          </article>
        </div>

        <div class="sticky-note sticky-note--static">
          <p>
            Hi, I'm Kurt Lazaruz Reyes, a Full Stack Web Developer building responsive web applications. I specialize in
            creating user-friendly interfaces and have a strong foundation in HTML, CSS, JavaScript, TypeScript, and
            Django. A graduate of Bachelor of Science in Information Technology at Systems Plus Computer College -
            Caloocan, where I'm expanding my skills in modern web development frameworks and database management.
          </p>
        </div>
      </div>
    </section>

    <!-- ============ EXPERIENCE ============ -->
    <section id="experience" class="section">
      <header class="section__head">
        <p class="section__kicker">Explore My</p>
        <h2 class="section__title">Experience</h2>
      </header>

      <div id="skills" class="skills">
        <div class="experience-section">
          <article v-for="exp in experiences" :key="exp.company" class="card experience-card">
            <h3 class="experience-card__company">{{ exp.company }}</h3>
            <p class="experience-card__position">{{ exp.position }}</p>
            <p class="experience-card__duration">{{ exp.duration }}</p>
            <ul class="experience-card__description">
              <li v-for="item in exp.description" :key="item">{{ item }}</li>
            </ul>
          </article>
        </div>

        <div class="skills-section">
          <div class="skill-group">
            <h3>Frontend</h3>
            <div class="skill-list">
              <div v-for="skill in frontendSkills" :key="skill.name" class="skill">
                <h4>{{ skill.name }}</h4>
              </div>
            </div>
          </div>

          <div class="skill-group">
            <h3>Backend &amp; Database</h3>
            <div class="skill-list">
              <div v-for="skill in backendSkills" :key="skill.name" class="skill">
                <h4>{{ skill.name }}</h4>
              </div>
            </div>
          </div>

          <div class="skill-group">
            <h3>Core Competencies</h3>
            <div class="skill-list">
              <div v-for="comp in skills.coreCompetencies" :key="comp" class="skill">
                <h4>{{ comp }}</h4>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ PROJECTS ============ -->
    <section id="projects" class="section">
      <header class="section__head">
        <p class="section__kicker">Check out my recent</p>
        <h2 class="section__title">Projects</h2>
      </header>

      <div id="project-list" class="projects">
        <article v-for="project in projects" :key="project.name" class="card project">
          <img
            class="project__logo"
            :src="project.logo"
            :alt="`${project.name} Logo`"
            @error="handleImageError($event, project.name)"
          />
          <h3>{{ project.name }}</h3>
          <p>{{ project.description }}</p>
          <div class="project__links">
            <a class="btn" :href="project.url" target="_blank" rel="noopener noreferrer">View Project</a>
          </div>
        </article>
      </div>
    </section>

    <!-- ============ CONTACTS ============ -->
    <section id="contacts" class="section">
      <header class="section__head">
        <p class="section__kicker">Get in touch</p>
        <h2 class="section__title">Contact Me</h2>
      </header>

      <ul class="contact-list">
        <li>
          <a class="btn" href="mailto:kurtlazaruzreyes@gmail.com">
            <CoBrandGmail />
            kurtlazaruzreyes@gmail.com
          </a>
        </li>
        <li>
          <a class="btn" href="https://www.linkedin.com/in/kurt-lazaruz-reyes-195432349/" target="_blank" rel="noopener noreferrer">
            <DeLinkedinOriginal />
            LinkedIn
          </a>
        </li>
        <li>
          <a class="btn" href="https://github.com/kurtlazaruzreyes" target="_blank" rel="noopener noreferrer">
            <AkGithubFill />
            GitHub
          </a>
        </li>
        <li>
          <a class="btn" href="https://gitlab.com" target="_blank" rel="noopener noreferrer">
            <DeGitlabOriginal />
            GitLab
          </a>
        </li>
      </ul>
    </section>
  </main>

  <footer class="site-footer">
    <p>&copy; 2026 Kurt Lazaruz Reyes. All rights reserved.</p>
  </footer>
</template>