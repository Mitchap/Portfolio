<template>
  <div
    ref="containerRef"
    :class="[
      'relative w-full bg-[#FAF9F6] text-neutral-900 overflow-x-clip transition-colors',
      isReducedMotion ? 'min-h-[90vh] py-16' : 'h-[160vh]'
    ]"
  >
    <!-- Sticky viewport frame for coordinated Hero & About Me sequence -->
    <div
      :class="[
        'w-full overflow-hidden flex items-center justify-center',
        isReducedMotion
          ? 'relative min-h-[85vh]'
          : 'sticky top-0 h-screen'
      ]"
    >
      <!-- Subtle Swiss Architectural Grid Reference -->
      <div class="absolute inset-0 pointer-events-none opacity-[0.035] flex justify-between max-w-7xl mx-auto px-6 md:px-12">
        <div class="w-px h-full bg-neutral-900"></div>
        <div class="w-px h-full bg-neutral-900 hidden md:block"></div>
        <div class="w-px h-full bg-neutral-900 hidden lg:block"></div>
        <div class="w-px h-full bg-neutral-900"></div>
      </div>

      <!-- ======================================================== -->
      <!-- LAYER 1: HERO INTRODUCTION & MECHANICAL KEYBOARD ASSEMBLY -->
      <!-- ======================================================== -->
      <div
        class="w-full max-w-7xl mt-14 md:mt-auto mx-auto px-6 sm:px-8 md:px-12 absolute inset-0 flex items-center pt-20 md:pt-24 pb-8 transition-opacity duration-150 ease-out z-10"
        :style="heroLayerStyle"
      >
        <div class="w-full grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-4 items-center">

          <!-- LEFT COLUMN: Primary Introduction Content -->
          <div class="lg:col-span-7 xl:col-span-8 flex flex-col justify-center z-20">

            <!-- Greeting (Preserving signature crimson badge) -->
            <div class="mb-3 md:mb-5">
              <p class="font-archivo font-medium text-sm sm:text-base md:text-xl text-neutral-800 flex items-center">
                <span>HEY! I'm</span>
                <span class="text-neutral-100 bg-[#C50000] px-2 py-0.5 ms-2 rounded-md font-semibold tracking-wide">
                  MITCH.
                </span>
              </p>
            </div>

            <!-- Primary Heading: SOLUTION ARCHITECT -->
            <div class="relative mt-1 md:mt-2">
              <h1 class="font-archivo font-black uppercase text-[2.75rem] sm:text-[4.2rem] md:text-[5.2rem] lg:text-[5.5rem] xl:text-[6rem] tracking-[-0.04em] leading-[0.88] text-neutral-900">
                Solution<br />
                <span class="inline-flex items-baseline">
                  Architect<span class="text-[#ED1B24] inline-block -translate-y-0.5 ml-0.5">.</span>
                </span>
              </h1>
            </div>

            <!-- Supporting Introduction: Location (Preserved typography & placement above CTA) -->
            <div class="mt-4 md:mt-6">
              <h2 class="font-karla text-base sm:text-lg md:text-2xl text-neutral-800 tracking-wide">
                From Escalante City, Philippines
              </h2>
            </div>

            <!-- Primary CTA Button (Positioned directly below the introduction) -->
            <div class="mt-7 md:mt-10">
              <a
                href="#about"
                @click="scrollToAbout"
                class="group inline-flex items-center gap-3.5 px-7 py-3.5 md:px-9 md:py-4 bg-neutral-900 text-neutral-50 font-archivo text-xs sm:text-sm font-bold tracking-[0.16em] uppercase hover:bg-[#ED1B24] focus:outline-none focus:ring-2 focus:ring-[#ED1B24] focus:ring-offset-4 focus:ring-offset-[#FAF9F6] transition-all duration-300 shadow-sm cursor-pointer"
              >
                <span>Learn more about me</span>
                <i class="fa-solid fa-arrow-down text-xs transform group-hover:translate-y-1 transition-transform duration-300"></i>
              </a>
            </div>

            <!-- Subtle Assembly Indicator (Dynamic State Feedback) -->
            <div
              v-if="!isReducedMotion"
              class="mt-8 md:mt-12 flex items-center gap-2.5 text-[11px] font-archivo font-medium tracking-[0.15em] text-neutral-400 uppercase transition-opacity duration-300"
            >
              <span
                class="inline-block w-1.5 h-1.5 rounded-full bg-neutral-400"
                :class="{ 'animate-pulse bg-[#ED1B24]': isAutoAssembling || isNavigatingToAbout }"
              ></span>
              <span>
                {{ statusMessage }}
              </span>
            </div>

          </div>

          <!-- RIGHT COLUMN: Supporting Mechanical Keyboard Visual -->
          <div
            class="
              lg:col-span-5 xl:col-span-4
              relative
              w-full
              flex items-center justify-center lg:justify-start
              pointer-events-none
              -mt-12 lg:mt-0
              z-10 md:mt-auto
            "
          >
            <!-- Offset wrapper to create deliberate right-edge cropping -->
            <div
              class="
                w-[125%] sm:w-[110%] md:w-[130%] lg:w-[208%] xl:w-[228%]
                translate-x-[15%] sm:translate-x-[18%] md:translate-x-[22%] lg:translate-x-[20%] xl:translate-x-[18%]
                transition-all duration-150 ease-out
                opacity-85 lg:opacity-100
              "
            >
              <HeroKeyboard
                :progress="effectiveAssemblyProgress"
                :reduced-motion="isReducedMotion"
              />
            </div>
          </div>

        </div>

        <!-- Architectural bottom coordinate rule -->
        <div class="absolute bottom-6 left-0 right-0 max-w-7xl mx-auto px-6 md:px-12 pe-52 md:pe-56 hidden md:flex justify-between items-center text-[10px] font-archivo font-mono tracking-[0.2em] text-neutral-400 uppercase pointer-events-none">
          <span>FIG. 01 — 65% MECHANICAL ASSEMBLY [CRIMSON ESC]</span>
          <span>LAT: 10.8406° N / LON: 123.4984° E</span>
          <span>FORM FOLLOWS FUNCTION</span>
        </div>
      </div>

      <!-- ======================================================== -->
      <!-- LAYER 2: ABOUT ME SECTION (COORDINATED OPACITY REVEAL)  -->
      <!-- ======================================================== -->
      <div
        id="about-content"
        class="w-full max-w-7xl mx-auto px-6 sm:px-8 md:px-12 absolute inset-0 flex items-center justify-center pt-20 md:pt-24 pb-8 transition-opacity duration-200 ease-out z-20"
        :style="aboutLayerStyle"
      >
        <div class="w-full flex flex-col items-center justify-center">

          <!-- Section Divider Accent -->
          <div
            class="flex flex-col justify-center text-center mb-6 md:mb-8 transition-transform duration-500 ease-out"
            :style="aboutInnerTransform(0)"
          >
            <i class="fa-solid fa-xmark text-[#ED1B24] text-sm md:text-base"></i>
            <div class="h-8 md:h-12 w-0.5 bg-neutral-900 mx-auto mt-2 rounded"></div>
          </div>

          <!-- About Me Content Block -->
          <div class="flex flex-col md:flex-row items-center justify-center gap-8 md:gap-12">
            <div
              class="flex flex-col font-archivo z-12 md:-me-30 transition-transform duration-500 ease-out"
              :style="aboutInnerTransform(1)"
            >
              <h2 class="text-2xl md:text-[3.8rem] text-neutral-800 font-medium leading-none">ABOUT ME:</h2>
              <h2 class="text-2xl md:text-[3.8rem] text-[#ED1B24] font-bold leading-none mb-3">MITCH BARCENILLA.</h2>
              <div class="h-1.5 w-20 md:h-3.5 md:w-52 bg-neutral-800"></div>

              <div class="mt-6 md:mt-8 font-archivo text-base md:text-lg w-full max-w-sm md:max-w-md leading-relaxed text-neutral-700">
                <p>
                  I work across web design, software development, automation, and solution architecture, with a focus on building clear and user-friendly digital systems.
                </p>
                <p class="mt-4">
                  Outside of work, I read novels, exercise, and brainstorm new ideas for my
                  <a
                    href="https://morsebit.vercel.app/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="underline transition duration-300 hover:text-[#ED1B24] font-medium"
                  >
                    start up brand.
                  </a>
                </p>
              </div>
            </div>

            <!-- Portrait Photo with Accent -->
            <div
              class="flex flex-row items-center mt-6 md:mt-auto transition-transform duration-500 ease-out"
              :style="aboutInnerTransform(2)"
            >
              <div class="h-36 w-16 md:h-64 md:w-32 bg-[#ED1B24] rounded-tl-full rounded-bl-full"></div>
              <img
                src="/images/Mitch-B&W.jpg"
                class="w-36 md:w-80 -ms-8 md:-ms-10 z-10 shadow-md"
                alt="Mitch Barcenilla portrait in black and white"
              />
            </div>
          </div>

        </div>
      </div>

    </div>

    <!-- Hidden anchor target at the end of the scroll container for native #about navigation -->
    <div id="about" class="absolute bottom-0 left-0 w-full h-1 pointer-events-none"></div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import HeroKeyboard from './HeroKeyboard.vue';

const containerRef = ref(null);
const scrollProgress = ref(0);
const isReducedMotion = ref(false);

const autoAssemblyProgress = ref(0);
const isAutoAssembling = ref(false);
const hasUserScrolled = ref(false);
const isNavigatingToAbout = ref(false);
// Dedicated progress ref for CTA/link-triggered disassembly — takes absolute priority
// over scroll-driven progress so the scroll event can't override the visual animation.
const navDisassemblyProgress = ref(1);

let autoAssemblyRaf = null;
let autoAssemblyTimer = null;
let hasScheduledAutoAssembly = false;

// Starts the auto-assembly animation (1.6s duration with left-to-right wave)
const startAutoAssembly = () => {
  if (isReducedMotion.value || hasUserScrolled.value || scrollProgress.value > 0.01) {
    autoAssemblyProgress.value = 1;
    return;
  }

  // Prevent multiple executions or re-entrancy
  if (isAutoAssembling.value || autoAssemblyProgress.value > 0) {
    return;
  }

  isAutoAssembling.value = true;
  if (autoAssemblyRaf) cancelAnimationFrame(autoAssemblyRaf);

  const duration = 1600; // ms
  const startTime = performance.now();

  const step = (now) => {
    // If user scrolled mid-animation, abort auto-assembly and hand off to scroll
    if (hasUserScrolled.value || scrollProgress.value > 0.01) {
      isAutoAssembling.value = false;
      return;
    }

    const elapsed = now - startTime;
    const p = Math.min(1, elapsed / duration);
    // Smooth cubic ease-in-out for the overall wave sweep
    const ease = p < 0.5 ? 4 * p * p * p : 1 - Math.pow(-2 * p + 2, 3) / 2;
    autoAssemblyProgress.value = ease;

    if (p < 1) {
      autoAssemblyRaf = requestAnimationFrame(step);
    } else {
      autoAssemblyProgress.value = 1;
      isAutoAssembling.value = false;
    }
  };

  autoAssemblyRaf = requestAnimationFrame(step);
};

// Schedule auto-assembly with 200ms delay after preloader completes
const scheduleAutoAssembly = () => {
  if (hasScheduledAutoAssembly || hasUserScrolled.value || scrollProgress.value > 0.01) return;
  hasScheduledAutoAssembly = true;

  if (autoAssemblyTimer) clearTimeout(autoAssemblyTimer);
  autoAssemblyTimer = setTimeout(() => {
    startAutoAssembly();
  }, 200); // 200ms delay as requested
};

// Effective assembly progress combining auto-assembly on load and scroll reverse
const effectiveAssemblyProgress = computed(() => {
  if (isReducedMotion.value) return 1;

  // CTA / navbar link click disassembly takes ABSOLUTE PRIORITY.
  // scrollProgress changes are ignored during this window so the
  // scroll event cannot override the visible wave animation.
  if (isNavigatingToAbout.value) return navDisassemblyProgress.value;

  // Once the user has scrolled, the scroll reverse drives the disassembly completely FIRST:
  if (hasUserScrolled.value || scrollProgress.value > 0.005) {
    const sp = scrollProgress.value;
    // Keyboard fully reverses/disassembles from 1 down to 0 over range [0.00 -> 0.35]
    if (sp <= 0.005) return 1;
    if (sp >= 0.35) return 0;
    const t = 1 - (sp - 0.005) / (0.35 - 0.005);
    return t * (2 - t);
  }

  // Otherwise, driven by the auto-assembly progress:
  return autoAssemblyProgress.value;
});

// Dynamic status feedback indicator
const statusMessage = computed(() => {
  if (isReducedMotion.value) return 'Assembly static [reduced motion]';
  const p = effectiveAssemblyProgress.value;
  const sp = scrollProgress.value;

  if (isNavigatingToAbout.value) {
    return '• Disassembling hardware metaphor...';
  }
  if (sp > 0.05) {
    return '• Reversing assembly metaphor [scroll progress]';
  }
  if (isAutoAssembling.value || (p > 0.05 && p < 0.98)) {
    return '• Assembling keycap wave [left to right]...';
  }
  if (p >= 0.98) {
    return '• Assembly complete • Scroll down to reverse';
  }
  return '• Architectural study [exploded state]';
});

// Hero layer fade-out: Hero stays 100% opaque during disassembly (0.00 -> 0.45)
// and only starts fading after disassembly is fully completed!
const heroLayerStyle = computed(() => {
  if (isReducedMotion.value) return { opacity: 1, pointerEvents: 'auto' };
  const p = scrollProgress.value;
  if (p <= 0.45) {
    return { opacity: 1, pointerEvents: 'auto' };
  }
  if (p >= 0.80) {
    return { opacity: 0, pointerEvents: 'none' };
  }
  const op = 1 - (p - 0.45) / (0.80 - 0.45);
  return {
    opacity: Number(op.toFixed(3)),
    pointerEvents: op < 0.1 ? 'none' : 'auto'
  };
});

// About Me layer fade-in: Stays hidden during disassembly and begins emerging at 0.48
const aboutLayerStyle = computed(() => {
  if (isReducedMotion.value) return { opacity: 1, pointerEvents: 'auto' };
  const p = scrollProgress.value;
  if (p <= 0.48) {
    return { opacity: 0, pointerEvents: 'none' };
  }
  if (p >= 0.82) {
    return { opacity: 1, pointerEvents: 'auto' };
  }
  const op = (p - 0.48) / (0.82 - 0.48);
  return {
    opacity: Number(op.toFixed(3)),
    pointerEvents: op < 0.2 ? 'none' : 'auto'
  };
});

// Subtle coordinated emergence for elements inside About Me
const aboutInnerTransform = (stepIndex) => {
  if (isReducedMotion.value) return {};
  const p = scrollProgress.value;
  if (p >= 0.82) return { transform: 'translate3d(0, 0, 0)' };
  const offset = Math.max(0, (0.82 - p) * 35 + stepIndex * 8);
  return { transform: `translate3d(0, ${offset.toFixed(1)}px, 0)` };
};

// Orchestrates disassembly first before scrolling/fading to About Me
const scrollToAbout = (e) => {
  if (e && e.preventDefault) e.preventDefault();
  if (!containerRef.value || isNavigatingToAbout.value) return;

  const rect = containerRef.value.getBoundingClientRect();
  const currentScrollY = window.scrollY || window.pageYOffset;
  const totalScrollable = containerRef.value.offsetHeight - window.innerHeight;
  const targetY = currentScrollY + rect.top + totalScrollable;

  // If already at or past the disassembled state, or reduced motion, scroll directly:
  if (isReducedMotion.value || scrollProgress.value >= 0.35 || effectiveAssemblyProgress.value <= 0.05) {
    window.scrollTo({ top: targetY, behavior: 'smooth' });
    history.replaceState(null, '', '#about');
    return;
  }

  // Snapshot the current assembled value so the wave starts from wherever it is now.
  const startVal = effectiveAssemblyProgress.value;
  navDisassemblyProgress.value = startVal;

  // Lock effectiveAssemblyProgress to navDisassemblyProgress — scroll events are now ignored.
  isNavigatingToAbout.value = true;
  if (autoAssemblyRaf) cancelAnimationFrame(autoAssemblyRaf);
  isAutoAssembling.value = false;

  const duration = 500; // ms — enough for the wave to visibly sweep back
  const startTime = performance.now();

  const step = (now) => {
    const elapsed = now - startTime;
    const p = Math.min(1, elapsed / duration);
    // Ease-in so the wave accelerates — feels deliberate
    const ease = p * p;
    navDisassemblyProgress.value = Math.max(0, startVal * (1 - ease));

    if (p < 1) {
      autoAssemblyRaf = requestAnimationFrame(step);
    } else {
      navDisassemblyProgress.value = 0;
      // Disassembly complete — NOW scroll to About Me.
      window.scrollTo({ top: targetY, behavior: 'smooth' });
      history.replaceState(null, '', '#about');
      // Keep isNavigatingToAbout true until the scroll settles so scroll-driven
      // progress doesn't snap the keyboard back to an intermediate value.
      setTimeout(() => {
        isNavigatingToAbout.value = false;
        // Sync autoAssemblyProgress with actual scroll state so returning to top works cleanly.
        autoAssemblyProgress.value = 0;
      }, 900);
    }
  };

  autoAssemblyRaf = requestAnimationFrame(step);
};

let rafId = null;

const updateScroll = () => {
  if (isReducedMotion.value || !containerRef.value) return;

  const rect = containerRef.value.getBoundingClientRect();
  const totalScrollable = containerRef.value.offsetHeight - window.innerHeight;

  if (totalScrollable <= 0) {
    scrollProgress.value = 0;
    return;
  }

  const scrolled = -rect.top;
  const progress = Math.min(Math.max(scrolled / totalScrollable, 0), 1);
  scrollProgress.value = progress;

  if (progress > 0.01) {
    hasUserScrolled.value = true;
  }
};

const onScroll = () => {
  if (rafId) return;
  rafId = requestAnimationFrame(() => {
    updateScroll();
    rafId = null;
  });
};

// Global click handler to intercept any link targeting #about (e.g. navbar links)
const handleDocumentClick = (e) => {
  const link = e.target.closest('a[href="#about"]');
  if (link) {
    e.preventDefault();
    scrollToAbout(e);
  }
};

const handleHash = () => {
  if (window.location.hash === '#about') {
    scrollToAbout();
  }
};

onMounted(() => {
  const mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
  isReducedMotion.value = mediaQuery.matches;

  const handleMotionChange = (e) => {
    isReducedMotion.value = e.matches;
  };

  if (mediaQuery.addEventListener) {
    mediaQuery.addEventListener('change', handleMotionChange);
  }

  window.addEventListener('scroll', onScroll, { passive: true });
  window.addEventListener('resize', onScroll, { passive: true });
  window.addEventListener('hashchange', handleHash);
  document.addEventListener('click', handleDocumentClick);

  // Trigger auto-assembly 200ms after loading finishes:
  window.addEventListener('preloader-finished', scheduleAutoAssembly, { once: true });

  // Fallback safeguard in case preloader already finished before mount:
  setTimeout(() => {
    scheduleAutoAssembly();
  }, 500);

  updateScroll();
  handleHash();
});

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId);
  if (autoAssemblyRaf) cancelAnimationFrame(autoAssemblyRaf);
  if (autoAssemblyTimer) clearTimeout(autoAssemblyTimer);
  window.removeEventListener('scroll', onScroll);
  window.removeEventListener('resize', onScroll);
  window.removeEventListener('hashchange', handleHash);
  document.removeEventListener('click', handleDocumentClick);
});
</script>

<style scoped>
h1, h2, p, span, a {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
