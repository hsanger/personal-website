<script>
  import Icon from "#lib/components/Icon.svelte";
  import kofiBtn from "#lib/assets/support_me_on_kofi_badge_red.png";
  import suroiImg from "#lib/assets/projects/suroi.png";
  import encycloSearchImg from "#lib/assets/projects/encyclosearch.png";
  import secondMemoryImg from "#lib/assets/projects/secondmemory.png";
  import encyclosphereWebsiteImg from "#lib/assets/projects/encyclosphere.org.png";
  import spritesheetcImg from "#lib/assets/projects/spritesheetc.png";
  import suroiBotImg from "#lib/assets/projects/suroibot.png";
  import nimbosumImg from "#lib/assets/projects/nimbosum.png";

  const socials = [
    ["https://github.com/hsanger", "simple-icons:github"],
    ["https://gitlab.com/users/hasanger/projects", "simple-icons:gitlab"],
    ["https://www.linkedin.com/in/henry-sanger-271a66345/", "custom:linkedin"],
    ["https://discord.gg/CH52GPwQ", "simple-icons:discord"],
    ["https://www.youtube.com/@hasanger", "simple-icons:youtube"],
    ["https://www.reddit.com/user/hasanger/", "simple-icons:reddit"]
  ];

  const skills = [
    ["HTML", "simple-icons:html5"],
    ["CSS", "simple-icons:css"],
    ["JavaScript", "simple-icons:javascript"],
    ["TypeScript", "simple-icons:typescript"],
    ["Bun", "simple-icons:bun"],
    ["Node.js", "simple-icons:nodedotjs"],
    ["Svelte", "simple-icons:svelte"],
    ["Java", "simple-icons:openjdk"],
    ["Jetty", "simple-icons:eclipsejetty"],
    ["Linux", "simple-icons:linux"],
    ["C++", "simple-icons:cplusplus"],
    ["Inkscape", "simple-icons:inkscape"]
  ];

  const projects = [
    {
      name: "Suroi",
      description: "Open-source 2D battle royale game",
      image: suroiImg,
      skills: ["simple-icons:html5", "simple-icons:css", "simple-icons:typescript", "simple-icons:bun", "simple-icons:svelte", "simple-icons:linux", "simple-icons:inkscape"],
      links: [
        { text: "Play", href: "https://suroi.io" },
        { text: "GitHub", href: "https://github.com/HasangerGames/suroi" }
      ]
    },
    {
      name: "EncycloSearch",
      description: "Open-source encyclopedia search engine & reader",
      image: encycloSearchImg,
      skills: ["simple-icons:openjdk", "simple-icons:eclipsejetty", "simple-icons:linux"],
      links: [
        { text: "Visit", href: "https://encyclosearch.org" },
        { text: "GitLab", href: "https://gitlab.com/ks_found/encycloengine" }
      ]
    },
    {
      name: "SecondMemory",
      description: "Open-source spaced repetition software",
      image: secondMemoryImg,
      skills: ["simple-icons:openjdk"],
      links: [
        { text: "GitLab", href: "https://gitlab.com/hasanger/secondmemory" },
        { text: "Website", href: "https://hasanger.gitlab.io/secondmemory-website/index.html" }
      ]
    },
    {
      name: "encyclosphere.org",
      description: "The website for the Knowledge Standards Foundation",
      image: encyclosphereWebsiteImg,
      skills: ["simple-icons:svelte", "simple-icons:linux"],
      links: [
        { text: "Visit", href: "https://encyclosphere.org" },
        { text: "GitLab", href: "https://gitlab.com/ks_found/encyclosphere.org" }
      ]
    },
    {
      name: "spritesheetc",
      description: "Ultra-fast spritesheet generator",
      image: spritesheetcImg,
      skills: ["simple-icons:cplusplus", "simple-icons:nodedotjs"],
      links: [
        { text: "NPM", href: "https://www.npmjs.com/package/spritesheetc" },
        { text: "GitHub", href: "https://github.com/HasangerGames/spritesheetc" }
      ]
    },
    {
      name: "SuroiBot",
      description: "Advanced custom Discord bot",
      image: suroiBotImg,
      skills: ["simple-icons:typescript", "simple-icons:bun"],
      links: [
        { text: "GitHub", href: "https://github.com/HasangerGames/suroi-bot" },
        { text: "Suroi Discord", href: "https://discord.suroi.io" }
      ]
    },
    {
      name: "Nimbosum",
      description: "Concept for a next-generation cloud solution",
      image: nimbosumImg,
      links: [
        { text: "Proposal", href: "https://github.com/Nimbosum" }
      ]
    }
  ];
</script>
<div class="flex flex-col gap-8 px-4 py-8 max-w-260 mx-auto justify-center text-center">
  <section id="intro" class="flex flex-col gap-4 items-center">
    <h1 class="font-bold text-3xl">Hi there! I'm Henry Sanger.</h1>
    <p>Columbus, Ohio-based web/game developer with {new Date().getFullYear() - 2012}+ years programming experience</p>
    <div class="flex flex-wrap gap-4 justify-center items-center">
      {#each socials as [href, iconSrc]}
        <a class="border-2 border-gray-400 rounded-full fill-gray-50 p-3" {href} target="_blank"><Icon src={iconSrc} size={8} /></a>
      {/each}
    </div>
  </section>
  <section id="skills">
    <h1 class="font-bold text-3xl mb-4">Skills</h1>
    <div class="flex flex-wrap gap-4 justify-center">
      {#each skills as [skillName, skillIcon]}
        <div class="item-container fill-gray-50 w-30">
          <Icon src={skillIcon} size={12} />
          <strong>{skillName}</strong>
        </div>
      {/each}
    </div>
  </section>
  <section id="projects" class="flex flex-col gap-4 items-center">
    <h1 class="font-bold text-3xl">Projects</h1>
    <p>I've been developing free, open-source software for almost 10 years. If you like what I do, please consider supporting me with a donation. Thanks for checking out my work!</p>
    <a href="https://ko-fi.com/hasanger" target="_blank"><img src={kofiBtn} width="168" height="89" alt="Support me on Ko-fi" /></a>
    <div class="flex flex-wrap gap-4 justify-center">
      {#each projects as project}
        <div class="border-2 border-gray-400 rounded-xl flex flex-col gap-2 justify-center items-center p-2 w-80">
          <img src={project.image} width="256" height="144" alt="{project.name} project" />
          <h2 class="font-bold text-2xl">{project.name}</h2>
          <p>{project.description}</p>
          <div class="flex gap-3 fill-gray-50">
            {#each project.skills as skill}
              <Icon src={skill} size={6} />
            {/each}
          </div>
          <div class="flex gap-5">
            {#each project.links as link}
              <a class="text-xl text-sky-300 underline" href={link.href} target="_blank">{link.text}</a>
            {/each}
          </div>
        </div>
      {/each}
    </div>
  </section>
</div>
