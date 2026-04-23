<script lang="ts">
  let isMenuOpen = $state(false);

  const navLinks = [
    { href: '#profile', label: 'Profile' },
    { href: '#skills', label: 'Skills' },
    { href: '#blog', label: 'Blog' },
    { href: '#contact', label: 'Contact' },
  ];

  const skills = [
    {
      name: 'Frontend Development',
      details: 'Building interactive, highly responsive UIs and single-page applications with modern frameworks.',
      category: 'Client',
      tools: ['SvelteKit', 'React', 'TypeScript', 'TailwindCSS'],
    },
    {
      name: 'Backend Architecture',
      details: 'Designing robust, scalable server-side systems and APIs capable of handling high traffic.',
      category: 'Server',
      tools: ['Node.js', 'Go', 'PostgreSQL', 'Redis'],
    },
    {
      name: 'Cloud & DevOps',
      details: 'Ensuring seamless delivery, smooth deployments, and resilient cloud infrastructure.',
      category: 'Infrastructure',
      tools: ['Docker', 'AWS', 'CI/CD pipelines', 'Linux'],
    },
  ];

  const posts = [
    {
      title: 'Building Scalable APIs with Go',
      excerpt: 'Lessons learned from designing microservices that handle thousands of requests per second with minimal latency.',
      date: 'Aug 14, 2026',
      readTime: '6 min read',
      link: '#'
    },
    {
      title: 'The Shift to Svelte 5 as a Default',
      excerpt: 'Why I moved from React to Svelte 5 for all my new projects, and how Runes transformed my state management.',
      date: 'Oct 02, 2026',
      readTime: '4 min read',
      link: '#'
    },
  ];

  function closeMenu() {
    isMenuOpen = false;
  }
</script>

<div class="min-h-screen w-full flex flex-col items-center bg-zinc-50 text-zinc-900 relative selection:bg-zinc-200 selection:text-zinc-900 overflow-x-hidden font-sans">
  
  <!-- Subtle Background Gradients -->
  <div class="pointer-events-none absolute inset-0 overflow-hidden w-full flex justify-center">
    <!-- Top right blob -->
    <div class="absolute -top-[20%] right-[10%] w-[60%] h-[60%] rounded-full bg-blue-100/40 blur-[100px] opacity-60"></div>
    <!-- Bottom left blob -->
    <div class="absolute top-[40%] left-[10%] w-[50%] h-[50%] rounded-full bg-emerald-50/50 blur-[100px] opacity-50"></div>
  </div>

  <!-- ─── Navbar ─── -->
  <nav class="fixed top-0 w-full z-50 transition-all duration-300 glass-panel border-b border-white/20 shadow-sm shadow-zinc-200/40 flex justify-center">
    <div class="w-full max-w-4xl px-6 h-16 flex items-center justify-between">
      <a href="#" class="group text-lg font-bold tracking-tighter flex items-center gap-1.5 transition-opacity">
        <div class="w-6 h-6 rounded-md bg-zinc-900 text-white flex items-center justify-center text-xs font-black shadow-md">
          M
        </div>
        mu'in<span class="text-zinc-400 font-medium transition-colors group-hover:text-zinc-600">.dev</span>
      </a>

      <!-- Desktop Links -->
      <div class="hidden md:flex items-center bg-white/50 backdrop-blur-md rounded-full border border-zinc-200 shadow-sm" style="gap: 1.5rem; padding: 0.5rem 1.5rem;">
        {#each navLinks as link}
          <a href={link.href}
             class="text-sm font-medium text-zinc-600 hover:text-zinc-900 hover:bg-white rounded-full transition-all duration-200" style="padding: 0.5rem 1.25rem;">
            {link.label}
          </a>
        {/each}
      </div>

      <!-- Desktop Right -->
      <div class="hidden md:flex items-center">
        <a href="mailto:mundzirmuin@gmail.com"
           class="text-[15px] font-medium text-white bg-zinc-900 hover:bg-zinc-800 rounded-full shadow-md shadow-zinc-900/10 transition-all active:scale-95 flex items-center justify-center" style="padding: 0.75rem 2.25rem;">
          Hire Me
        </a>
      </div>

      <!-- Mobile Toggle -->
      <button class="md:hidden flex items-center p-2 text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 rounded-lg transition-colors"
              onclick={() => isMenuOpen = !isMenuOpen}
              aria-label="Toggle Menu">
        {#if isMenuOpen}
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
        {:else}
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></svg>
        {/if}
      </button>
    </div>

    <!-- Mobile Dropdown -->
    {#if isMenuOpen}
      <div class="md:hidden absolute top-full left-0 w-full glass-panel border-b border-zinc-200 px-6 py-4 flex flex-col gap-2 origin-top animate-fade-in shadow-lg">
        {#each navLinks as link}
          <a href={link.href}
             onclick={closeMenu}
             class="px-4 py-3 text-sm font-medium text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 rounded-lg transition-all">
            {link.label}
          </a>
        {/each}
        <div class="h-px w-full bg-zinc-200 my-2"></div>
        <a href="mailto:mundzirmuin@gmail.com"
           onclick={closeMenu}
           class="px-4 py-3 text-sm font-medium text-center text-white bg-zinc-900 hover:bg-zinc-800 rounded-lg transition-all">
          Hire Me
        </a>
      </div>
    {/if}
  </nav>

  <!-- ─── Main Content ─── -->
  <main class="w-full flex-1 flex flex-col items-center relative z-10 px-6 overflow-hidden">
    <div class="w-full max-w-4xl flex flex-col items-center">

      <!-- ─── Hero / Profile ─── -->
      <section id="profile" class="w-full pb-24 lg:pb-32 animate-fade-in-up flex justify-center" style="padding-top: 110px;">
        <div class="w-full max-w-3xl flex flex-col items-center text-center gap-8">

          <!-- Status Badge -->
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-emerald-50 border border-emerald-100 text-emerald-700 text-xs font-semibold shadow-sm hover:shadow-md transition-shadow cursor-default">
            <span class="relative flex h-2 w-2">
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
              <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
            </span>
            Open to networking & collaboration
          </div>

          <!-- Title -->
          <h1 class="text-5xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-zinc-900 leading-[1.05]">
            Engineering digital <span class="text-transparent bg-clip-text bg-gradient-to-r from-zinc-900 via-zinc-600 to-zinc-400">experiences.</span>
          </h1>

          <!-- Bio & Location -->
          <div class="flex flex-col items-center gap-4 max-w-2xl text-zinc-600">
            <p class="text-lg leading-relaxed">
              I'm a Full Stack Developer specializing in bridging the gap between exceptional design and robust backend architecture. I build scalable, accessible, and performant web applications.
            </p>
            <div class="flex items-center justify-center gap-2 text-sm font-medium text-zinc-500">
               <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg>
               Based in Bandung, ID
            </div>
          </div>

          <!-- CTAs -->
          <div class="flex flex-wrap items-center justify-center pt-4" style="gap: 1.5rem; margin-top: 1.5rem;">
            <a href="mailto:mundzirmuin@gmail.com"
               class="group inline-flex items-center justify-center text-white bg-zinc-900 hover:bg-zinc-800 shadow-xl shadow-zinc-900/20 transition-all hover:-translate-y-0.5 active:translate-y-0"
               style="border-radius: 9999px; font-weight: 600; font-size: 1rem; padding: 0 2.5rem; height: 3.5rem;">
               Let's collaborate
               <svg class="transition-transform group-hover:translate-x-1" style="margin-left: 0.5rem;" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
            </a>
            <a href="https://github.com/muinmundzir" target="_blank" rel="noopener noreferrer"
               class="group inline-flex items-center justify-center border border-zinc-300 bg-white/50 backdrop-blur-sm text-zinc-900 hover:bg-white hover:border-zinc-400 shadow-sm transition-all hover:-translate-y-0.5 active:translate-y-0"
               style="border-radius: 9999px; font-weight: 600; font-size: 1rem; padding: 0 2.5rem; height: 3.5rem;">
              <svg style="margin-right: 0.5rem;" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0 1 12 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>
              GitHub Profile
            </a>
          </div>
        </div>
      </section>

      <!-- ─── Divider ─── -->
      <div class="h-px w-full bg-gradient-to-r from-transparent via-zinc-200 to-transparent" style="margin-top: 3rem; margin-bottom: 3rem;"></div>

      <!-- ─── Skills ─── -->
      <section id="skills" class="w-full flex justify-center" style="padding-top: 3rem; padding-bottom: 3rem;">
        <div class="w-full max-w-4xl">
          <div class="flex flex-col items-center text-center gap-2 mb-12" style="margin-bottom: 4rem;">
            <h2 class="text-sm font-bold uppercase tracking-widest text-zinc-500 flex items-center justify-center gap-3">
              <span class="w-8 h-px bg-zinc-300 relative"><span class="absolute right-full mr-2 w-8 h-px bg-zinc-300"></span></span> Core Competencies
            </h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900 mt-2">Tools I use to build</h3>
          </div>

          <div class="skills-grid">
            {#each skills as skill}
              <div class="skill-card">
                <div class="skill-icon-wrapper">
                   {#if skill.category === 'Client'}
                     <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></svg>
                   {:else if skill.category === 'Server'}
                     <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/></svg>
                   {:else}
                     <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2v20"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
                   {/if}
                </div>
                <h4 style="font-size: 1.25rem; font-weight: 700; margin-bottom: 0.75rem; color: #18181b;">{skill.name}</h4>
                <p style="color: #52525b; line-height: 1.625; margin-bottom: 1.5rem; font-size: 0.875rem;">
                  {skill.details}
                </p>
                <div class="tools-container">
                  {#each skill.tools as tool}
                    <span class="tool-badge">
                      {tool}
                    </span>
                  {/each}
                </div>
              </div>
            {/each}
          </div>
        </div>
      </section>

      <!-- ─── Divider ─── -->
      <div class="h-px w-full bg-gradient-to-r from-zinc-200 via-zinc-300 to-zinc-200" style="margin-top: 3rem; margin-bottom: 3rem;"></div>

      <!-- ─── Blog ─── -->
      <section id="blog" class="w-full flex justify-center" style="padding-top: 3rem; padding-bottom: 3rem;">
        <div class="w-full max-w-4xl">
          <div class="flex flex-col items-center text-center gap-2 mb-12" style="margin-bottom: 4rem;">
            <h2 class="text-sm font-bold uppercase tracking-widest text-zinc-500 flex items-center justify-center gap-3">
              <span class="w-8 h-px bg-zinc-300 relative"><span class="absolute right-full mr-2 w-8 h-px bg-zinc-300"></span></span> Writing
            </h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900 mt-2">Engineering Insights</h3>
          </div>

          <div class="blog-container">
            {#each posts as post}
              <a href={post.link} class="blog-card">
                <div class="blog-layout">
                  <div class="blog-content">
                    <div class="blog-meta">
                      <span class="blog-date">{post.date}</span>
                      <span class="blog-dot"></span>
                      <span class="blog-read-time">{post.readTime}</span>
                    </div>
                    <h4 class="blog-title">{post.title}</h4>
                    <p class="blog-excerpt">{post.excerpt}</p>
                  </div>
                  <div class="blog-arrow">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                  </div>
                </div>
              </a>
            {/each}
          </div>
        </div>
      </section>

      <!-- ─── Divider ─── -->
      <div class="h-px w-full bg-gradient-to-r from-zinc-200 via-zinc-300 to-zinc-200 my-4"></div>

      <!-- ─── Contact ─── -->
      <section id="contact" class="w-full flex justify-center relative z-10 px-6" style="margin-top: 3rem; margin-bottom: 4rem;">
        <div class="relative overflow-hidden bg-zinc-900 text-center shadow-xl w-full" style="border-radius: 2rem; padding: 5rem 2rem; max-width: 56rem;">
          <!-- Decor blobs -->
          <div class="absolute -top-[50%] -right-[20%] w-96 h-96 bg-blue-500/20 blur-[100px] rounded-full point-events-none"></div>
          <div class="absolute -bottom-[50%] -left-[20%] w-96 h-96 bg-emerald-500/20 blur-[100px] rounded-full point-events-none"></div>
          
          <div class="relative z-10 flex flex-col items-center gap-6 w-full">
            <h2 class="text-4xl sm:text-5xl font-bold tracking-tight text-white mb-2">Have a project in mind?</h2>
            <p class="text-zinc-400 max-w-lg text-lg leading-relaxed content-center mx-auto">
              Whether you want to discuss software engineering, network together, or have an exciting freelance opportunity, my inbox is always open. Let's build something exceptional!
            </p>
            <a href="mailto:mundzirmuin@gmail.com"
               class="mt-4 group inline-flex items-center justify-center text-zinc-900 bg-white hover:bg-zinc-100 shadow-xl transition-all duration-300 hover:scale-105 active:scale-95" style="height: 3.5rem; padding: 0 2rem; border-radius: 9999px; font-weight: 600; font-size: 1rem;">
              Send an email
              <svg class="transition-transform group-hover:translate-x-1" style="margin-left: 0.5rem;" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
            </a>
          </div>
        </div>
      </section>

    </div>
  </main>

  <!-- ─── Footer ─── -->
  <footer class="footer-container">
    <div class="footer-content">
      <div class="footer-brand">
         <div class="footer-logo">M</div>
         <div class="footer-copyright">
          © {new Date().getFullYear()} M. Mu'in Mundzir.
          <span>Engineered with Svelte & Tailwind</span>
        </div>
      </div>
      
      <div class="footer-socials">
        <a href="https://github.com/muinmundzir" target="_blank" rel="noopener noreferrer" class="footer-social-link" aria-label="GitHub">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0 1 12 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>
        </a>
        <a href="mailto:mundzirmuin@gmail.com" class="footer-social-link" aria-label="Email">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
        </a>
      </div>
    </div>
  </footer>
</div>

<style>
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
    width: 100%;
  }
  .skill-card {
    position: relative;
    border-radius: 1.5rem;
    border: 1px solid #e4e4e7;
    background: rgba(255, 255, 255, 0.6);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    padding: 2.5rem;
    text-align: left;
    transition: all 0.3s ease;
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .skill-card:hover {
    background: #ffffff;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.01);
    transform: translateY(-4px);
    border-color: #d4d4d8;
  }
  .skill-icon-wrapper {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    height: 3.5rem;
    width: 3.5rem;
    border-radius: 1rem;
    background-color: #f4f4f5;
    color: #3f3f46;
    margin-bottom: 1.5rem;
    transition: all 0.3s ease;
  }
  .skill-card:hover .skill-icon-wrapper {
    transform: scale(1.1);
    background-color: #18181b;
    color: #ffffff;
  }
  .tool-badge {
    background-color: #f4f4f5;
    color: #3f3f46;
    border: 1px solid #e4e4e7;
    padding: 0.375rem 0.75rem;
    border-radius: 0.375rem;
    font-size: 0.6875rem;
    font-weight: 600;
    letter-spacing: 0.025em;
  }
  .tools-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: auto;
  }
  .blog-container {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    width: 100%;
    text-align: left;
  }
  .blog-card {
    display: block;
    position: relative;
    border-radius: 1.5rem;
    border: 1px solid #e4e4e7;
    background: rgba(255, 255, 255, 0.6);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    padding: 2rem;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    text-decoration: none;
  }
  .blog-card:hover {
    background: #ffffff;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.02);
    transform: translateY(-4px);
    border-color: #a1a1aa;
  }
  .blog-layout {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }
  @media (min-width: 640px) {
    .blog-layout {
      flex-direction: row;
      justify-content: space-between;
      align-items: center;
      gap: 2rem;
    }
  }
  .blog-content {
    flex: 1;
  }
  .blog-meta {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 0.75rem;
  }
  .blog-date {
    font-size: 0.75rem;
    font-weight: 700;
    color: #71717a;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }
  .blog-dot {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background-color: #d4d4d8;
  }
  .blog-read-time {
    font-size: 0.75rem;
    font-weight: 600;
    color: #52525b;
    background-color: #f4f4f5;
    padding: 0.25rem 0.75rem;
    border-radius: 9999px;
  }
  .blog-title {
    font-size: 1.5rem;
    font-weight: 700;
    color: #18181b;
    margin-bottom: 0.75rem;
    transition: color 0.2s ease;
  }
  .blog-card:hover .blog-title {
    color: #09090b;
  }
  .blog-excerpt {
    color: #52525b;
    line-height: 1.625;
    font-size: 1rem;
    margin: 0;
  }
  .blog-arrow {
    display: none;
  }
  @media (min-width: 640px) {
    .blog-arrow {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 3.5rem;
      height: 3.5rem;
      border-radius: 50%;
      border: 1px solid #e4e4e7;
      background-color: #f4f4f5;
      color: #a1a1aa;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      flex-shrink: 0;
    }
    .blog-card:hover .blog-arrow {
      background-color: #18181b;
      color: #ffffff;
      border-color: transparent;
      transform: rotate(-45deg) scale(1.1);
    }
  }
  .footer-container {
    width: 100%;
    border-top: 1px solid rgba(228, 228, 231, 1);
    background: rgba(255, 255, 255, 0.7);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    display: flex;
    justify-content: center;
    padding: 2rem 1.5rem 3rem 1.5rem;
    position: relative;
    z-index: 10;
  }
  .footer-content {
    width: 100%;
    max-width: 56rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    gap: 1.5rem;
  }
  @media (min-width: 640px) {
    .footer-content {
      flex-direction: row;
    }
  }
  .footer-brand {
    display: flex;
    align-items: center;
    gap: 1rem;
  }
  .footer-logo {
    width: 2.25rem;
    height: 2.25rem;
    border-radius: 0.5rem;
    background-color: #18181b;
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.875rem;
    font-weight: 800;
  }
  .footer-copyright {
    font-size: 0.875rem;
    font-weight: 600;
    color: #52525b;
    display: flex;
    flex-direction: column;
  }
  .footer-copyright span {
    font-size: 0.75rem;
    color: #a1a1aa;
    margin-top: 0.125rem;
    font-weight: 500;
  }
  .footer-socials {
    display: flex;
    align-items: center;
    gap: 1rem;
  }
  .footer-social-link {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 2.5rem;
    height: 2.5rem;
    border-radius: 50%;
    background-color: #f4f4f5;
    color: #71717a;
    border: 1px solid #e4e4e7;
    transition: all 0.3s ease;
  }
  .footer-social-link:hover {
    background-color: #18181b;
    color: #ffffff;
    border-color: #18181b;
    transform: translateY(-3px);
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  }
</style>
