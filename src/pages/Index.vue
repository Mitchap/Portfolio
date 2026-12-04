<script setup>
import HeroSection from '@/components/HeroSection.vue';
</script>

<template data-v-app>
  <!-- hero & about me coordinated sequence -->
  <HeroSection />

  <!-- experience -->
  <section id="experience" class="pt-10 md:pt-20">
          <!-- Section Divider Accent -->
          <div
            class="hidden md:flex flex-col justify-center text-center"
          >
            <i class="fa-solid fa-xmark text-[#ED1B24] text-sm md:text-base"></i>
            <div class="h-8 md:h-12 w-0.5 bg-neutral-900 mx-auto mt-2 rounded"></div>
          </div>

    
    <!-- SECTION HEADER -->
    <div
      v-motion
      :initial="{ opacity: 0, x: -40 }"
      :visible-once="{ opacity: 1, x: 0, transition: { duration: 700, ease: 'easeOut' } }"
      class="flex flex-col items-center justify-center ms-40 md:ms-[50rem] mb-10 md:mb-20"
    >
      <h1 class="text-2xl md:text-[3rem] font-bold font-archivo uppercase">EXPERIENCE</h1>
      <div class="h-0.5 md:h-1 w-32 md:w-80 bg-[#ED1B24]"></div>
      <div class="flex flex-row gap-5">
        <p>+</p>
        <p>+</p>
        <p>+</p>
      </div>

    </div>

    <!-- ========================= -->
    <!-- SOLUTION ARCHITECT -->
    <!-- ========================= -->
    <div class="mx-10 md:mx-40">

      <div class="mb-32">

        <div
          v-motion
          :initial="{ opacity: 0, y: 25 }"
          :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, ease: 'easeOut' } }"
          class="mb-10 text-center md:text-left"
        >
          <h2 class="text-xl md:text-3xl font-bold uppercase">Solution Architect</h2>
          <p class="text-neutral-500">
            Ninja Tribe Solutions Inc. | July 2025 – April 2026
          </p>
        </div>

        <div class="flex flex-col md:flex-row justify-center items-center gap-20 mb-20">

          <div
            v-motion
            :initial="{ opacity: 0, x: -40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
            class="shrink-0"
          >
            <img
              class="w-40 md:w-80 shadow-md rounded-lg"
              src="/images/Bantay-pusta.png"
              alt="BantayPusta System"
            />
          </div>

          <div
            v-motion
            :initial="{ opacity: 0, x: 40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
          >
            <p class="text-sm text-neutral-500 uppercase mb-2">
              Production System
            </p>

            <h3 class="text-xl md:text-[3rem] font-medium font-archivo mb-2">
              BantayPusta
            </h3>

            <ul class="text-neutral-700 text-sm md:text-md leading-6 list-disc pl-5 space-y-1">
              <li>Provided solution architecture and technical guidance for a production SaaS gambling-blocking
                and content management system deployed on Microsoft Azure and distributed through the Google Play Store and Apple App Store.</li>
              <li>Defined system structure and supported implementation decisions across application components</li>
              <li>Coordinated with internal stakeholders and client representatives during final delivery and stabilization phases</li>
            </ul>
          </div>

        </div>
      </div>

      <!-- ========================= -->
      <!-- POWER PLATFORM -->
      <!-- ========================= -->
      <div class="mb-32">

        <div
          v-motion
          :initial="{ opacity: 0, y: 25 }"
          :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, ease: 'easeOut' } }"
          class="mb-10 text-center md:text-left"
        >
          <h2 class="text-xl md:text-3xl font-bold uppercase">Power Platform Developer</h2>
          <p class="text-neutral-500">
            <span class="italic">Temporary deployment to Ninja Tribe Solutions Inc.</span> <br>
            Coders Tribe IT Solutions | Oct 2024 – Jan 2025
          </p>
        </div>

        <div class="flex flex-col md:flex-row justify-center items-center gap-20 mb-20">

          <div
            v-motion
            :initial="{ opacity: 0, x: -40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
            class="shrink-0"
          >
            <img
              class="w-40 md:w-80 shadow-md rounded-lg"
              src="/images/camaya.png"
              alt="Automation System"
            />
          </div>

          <div
            v-motion
            :initial="{ opacity: 0, x: 40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
          >
            <p class="text-sm text-neutral-500 uppercase mb-2">
              Enterprise Automation
            </p>

            <h3 class="text-xl md:text-[3rem] font-medium font-archivo mb-2">
              CRM–ERP Integration Workflows
            </h3>
            <ul class="text-neutral-700 text-sm md:text-md leading-6 list-disc pl-5 space-y-1">
              <li>Developed and maintained Microsoft Power Automate workflows supporting CRM–ERP data synchronization for enterprise operations</li>
              <li>Assisted in implementation, testing, and refinement of automation solutions across business workflows</li>
              <li>Coordinated with stakeholders to improve workflow logic, data synchronization, and notification processes</li>
            </ul>
          </div>

        </div>
      </div>

      <!-- ========================= -->
      <!-- TRAINING OFFICER -->
      <!-- ========================= -->
      <div class="mb-32">

        <div
          v-motion
          :initial="{ opacity: 0, y: 25 }"
          :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, ease: 'easeOut' } }"
          class="mb-10 text-center md:text-left"
        >
          <h2 class="text-xl md:text-3xl font-bold uppercase">Training Officer</h2>
          <p class="text-neutral-500">
            Coders Tribe IT Solutions | June 2024 – July 2025
          </p>
        </div>

        <div class="flex flex-col md:flex-row justify-center items-center gap-20">

          <div
            v-motion
            :initial="{ opacity: 0, x: -40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
            class="shrink-0"
          >
            <img
              class="w-40 md:w-80 shadow-md rounded-lg"
              src="/images/teachertribe.png"
              alt="TeacherTribe System"
            />
          </div>

          <div
            v-motion
            :initial="{ opacity: 0, x: 40 }"
            :visible-once="{ opacity: 1, x: 0, transition: { duration: 800, ease: 'easeOut' } }"
          >
            <p class="text-sm text-neutral-500 uppercase mb-2">
              Internal Training Platform
            </p>

            <h3 class="text-xl md:text-[3rem] font-medium font-archivo mb-2">
              TeacherTribe
            </h3>

            <ul class="text-neutral-700 text-sm md:text-md leading-6 list-disc pl-5 space-y-1">
              <li>Delivered technical training, mentorship, and software development support under an industry partnership with the Negros Occidental Language and Information Technology Center (NOLITC)</li>
              <li>Led the development of TeacherTribe, an internal web-based assessment system used during training operations</li>
              <li>Supported structured exam delivery and training workflow processes through system-based implementation and guidance</li>
            </ul>
          </div>

        </div>
      </div>
    </div>
  </section>

  <!-- credentials -->
  <section id="credentials" class="pb-40 px-4 md:px-10">

    <!-- section heading -->
    <div
      v-motion
      :initial="{ opacity: 0, x: -40 }"
      :visible-once="{ opacity: 1, x: 0, transition: { duration: 700, ease: 'easeOut' } }"
      class="flex flex-row items-center justify-center md:justify-start md:ms-[10%] mb-20"
    >
      <h1 class="text-2xl md:text-[3rem] font-bold font-archivo uppercase">
        credentials<span class="text-[#ED1B24] text-[4rem] md:text-[8rem]">.</span>
      </h1>
    </div>

    <!-- cards container -->
    <div class="flex flex-col items-center md:-ms-60 gap-40 md:gap-64">

      <section
        id="az900"
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 850, ease: 'easeOut' } }"
        class="relative w-full max-w-[700px] aspect-[6/4]"
      >
        <!-- back card -->
        <div class="absolute inset-0 bg-neutral-200 shadow-[4px_4px_0px_#a1a1a1]">
          <div class="flex justify-center">
            <p
              class="
                mt-6 md:mt-10
                font-archivo
                text-center
                text-xs md:text-xl
                uppercase
                px-4
                [word-spacing:0.4rem]
                md:[word-spacing:1rem]
              "
            >
              Microsoft Certified | Azure Fundamentals
            </p>
          </div>
        </div>

        <!-- front card -->
        <div
          class="
            absolute
            top-[25%]
            left-[10%] md:left-[20%]
            w-[85%]
            h-[85%]
            md:w-[100%]
            md:h-[100%]
            bg-neutral-200
            shadow-[-12px_-12px_5px_rgba(0,0,0,0.15)]
          "
        >
          <a
            href="https://learn.microsoft.com/api/credentials/share/en-us/Mitch-0753/6C4A1110B6031A6?sharingId=68048B339D41CFFA"
            class="block w-full h-full"
            target="_blank"
          >
            <img
              class="w-full h-full object-cover"
              src="/images/az900.jpg"
              alt="AZ900 Certificate"
            />
          </a>
        </div>
      </section>

      <section
        id="csharp"
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 850, delay: 100, ease: 'easeOut' } }"
        class="relative w-full max-w-[700px] aspect-[5/3]"
      >
        <!-- back card -->
        <div class="absolute inset-0 bg-neutral-200 shadow-[4px_4px_0px_#a1a1a1]">
          <div class="flex justify-center">
            <p
              class="
                mt-6 md:mt-10
                font-archivo
                text-center
                text-xs md:text-xl
                uppercase
                px-4
                [word-spacing:0.4rem]
                md:[word-spacing:1rem]
              "
            >
              Foundational C# | Microsoft
            </p>
          </div>
        </div>

        <!-- front card -->
        <div
          class="
            absolute
            top-[25%]
            left-[10%] md:left-[20%]
            w-[85%]
            h-[85%]
            md:w-[100%]
            md:h-[100%]
            bg-neutral-200
            shadow-[-12px_-12px_5px_rgba(0,0,0,0.15)]
          "
        >
          <a
            href="https://www.freecodecamp.org/certification/fcc5e741d3f-c12b-4078-ba73-10657908bc5a/foundational-c-sharp-with-microsoft"
            class="block w-full h-full"
            target="_blank"
          >
            <img
              class="w-full h-full object-cover"
              src="/images/csharp.jpg"
              alt="Foundational C# Certificate"
            />
          </a>
        </div>
      </section>

    </div>
  </section>

  <!-- contact me -->
  <section id="contact" class="py-16 mt-20">
    <div
      v-motion
      :initial="{ opacity: 0, y: -30 }"
      :visible-once="{ opacity: 1, y: 0, transition: { duration: 700, ease: 'easeOut' } }"
      class="flex flex-row items-center justify-center me-40 md:me-[50rem] mb-20 md:mb-40 gap-2 md:gap-5"
    >
      <div class="w-1 h-5 md:w-4 md:h-10 bg-[#ED1B24] -skew-x-24"></div>
      <h1 class="text-2xl md:text-[3rem] text-neutral-800 font-bold font-archivo uppercase">CONTACT ME</h1>


    </div>

    <div
      v-motion
      :initial="{ opacity: 0, y: 30 }"
      :visible-once="{ opacity: 1, y: 0, transition: { duration: 800, ease: 'easeOut' } }"
      class="flex flex-col md:flex-row gap-10 md:gap-20 mx-10 md:mx-auto items-start md:justify-center md:items-center"
    >
      <div class="flex flex-col">
        <a id="email" href="mailto:barcenilla.mitch@outlook.com"
          class="ms-5 hover:text-[#ED1B24] transition duration-150"><i class="fa-regular fa-envelope"></i>
          barcenilla.mitch@outlook.com</a>
      </div>
      <div class="flex flex-col">
        <a href="https://www.facebook.com/0100.010O"
          class="ms-5 hover:text-[#ED1B24] transition duration-150"><i
            class="fa-brands fa-square-facebook"></i> Mitch Barcenilla</a>
      </div>
      <div class="flex flex-col">
        <a href="https://www.instagram.com/imytchyou/"
          class="ms-5 hover:text-[#ED1B24] transition duration-150"><i class="fa-brands fa-instagram"></i>
          imytchyou</a>
      </div>
      <div class="flex flex-col">
        <a href="https://github.com/Mitchap" class="ms-5 hover:text-[#ED1B24] transition duration-150"><i
            class="fa-brands fa-square-github"></i> Mitchap</a>
      </div>
    </div>

    <div
      v-motion
      :initial="{ opacity: 0, scale: 0.85 }"
      :visible-once="{ opacity: 1, scale: 1, transition: { duration: 850, ease: 'easeOut' } }"
      class="flex flex-col relative border-1 border-neutral-400 w-20 h-20 md:w-52 md:h-52 mx-auto -mt-20 -z-20"
    >
      <div class="absolute border-1 border-neutral-400 w-20 h-20 md:w-52 md:h-52 bottom-[20px] left-[20px]"></div>
    </div>
  </section>

</template>

<style>
.btn-accent-glow {
  --accent: #ED1B24;
  position: relative;
  isolation: isolate;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.65);
  border: 1px solid transparent;
  color: #262626;
  text-decoration: none;
  transition:
    transform 300ms ease-in-out,
    background-color 300ms ease-in-out,
    color 300ms ease-in-out;
}

.btn-accent-glow::before {
  content: "";
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  padding: 4px;
  background: linear-gradient(
    120deg,
    #ED1B24,
    #8F1016,
    #333333,
    #ED1B24,
    #F65B61,
    #ED1B24
  );
  background-size: 300% 300%;
  animation: accent-border-flow 6s linear infinite;
  mask: linear-gradient(#fff 0 0) content-box,
    linear-gradient(#fff 0 0);;
  -webkit-mask:
    linear-gradient(#fff 0 0) content-box,
    linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  z-index: -1;
  pointer-events: none;
}

.btn-accent-glow::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: var(--accent);
  filter: blur(12px);
  opacity: 0.10;
  z-index: -2;
  pointer-events: none;
  transition: opacity 300ms ease-in-out;
}

.btn-accent-glow:hover {
  background: rgba(237, 27, 36, 0.85);
  color: #ffffff;
  transform: scale(1.05);
}

.btn-accent-glow:hover::after {
  opacity: 0.35;
}

@keyframes accent-border-flow {
  0% {
    background-position: 0% 50%;
  }
  100% {
    background-position: 300% 50%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .btn-accent-glow,
  .btn-accent-glow::before,
  .btn-accent-glow::after {
    animation: none;
    transition: none;
  }
}
</style>

