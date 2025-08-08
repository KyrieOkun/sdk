<template>
  <div class="about">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="about-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            About <span class="text-gradient">KraftMind</span>
          </h1>
          <p class="hero-description">
            We're a pioneering AI company dedicated to creating intelligent agents that transform how businesses operate, 
            innovate, and grow in the digital age.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Mission Section -->
    <section class="mission section">
      <div class="container">
        <div class="mission-grid">
          <div class="mission-content fade-in">
            <h2 class="section-title">Our Mission</h2>
            <p class="mission-text">
              To democratize artificial intelligence by building intelligent agents that amplify human potential 
              and solve complex business challenges at scale.
            </p>
            <p class="mission-text">
              We believe AI should augment human creativity and decision-making, not replace it. Our agents are 
              designed to work alongside teams, learning from their expertise and enhancing their capabilities.
            </p>
          </div>
          <div class="mission-visual fade-in">
            <div class="visual-grid">
              <div class="visual-item" v-for="item in missionItems" :key="item.id">
                <div class="visual-icon text-blue-500">
                  <component :is="item.icon" :size="32" />
                </div>
                <div class="visual-text">{{ item.text }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Values Section -->
    <section class="values section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Our Core Values</h2>
          <p class="section-description">
            The principles that guide our innovation and shape our company culture.
          </p>
        </div>
        
        <div class="values-grid">
          <div class="value-card glass-card fade-in" v-for="value in values" :key="value.id">
            <div class="value-icon text-blue-500">
              <component :is="value.icon" :size="48" />
            </div>
            <h3 class="value-title">{{ value.title }}</h3>
            <p class="value-description">{{ value.description }}</p>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Join Us CTA -->
    <section class="join-cta section">
      <div class="container">
        <div class="cta-content glass-card fade-in">
          <h2 class="cta-title">Join Our Journey</h2>
          <p class="cta-description">
            Be part of the team that's reshaping the future of intelligent automation.
          </p>
          <div class="cta-actions">
            <a href="mailto:careers@kraftmind.com" class="btn-primary">View Open Positions</a>
            <a href="/contact#contact-form" class="btn-secondary">Partner With Us</a>
          </div>
        </div>
      </div>
    </section>
    
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import NavBar from '@/components/NavBar.vue'
import Footer from '@/components/Footer.vue'
import { Target, Rocket, Handshake, Microscope, Zap, Star, Compass, Globe, TrendingUp, Shield } from 'lucide-vue-next'

const missionItems = ref([
  { id: 1, icon: Target, text: 'Precision AI' },
  { id: 2, icon: Rocket, text: 'Innovation' },
  { id: 3, icon: Handshake, text: 'Collaboration' },
  { id: 4, icon: Microscope, text: 'Research' },
  { id: 5, icon: Zap, text: 'Performance' },
  { id: 6, icon: Star, text: 'Excellence' }
])

const values = ref([
  {
    id: 1,
    icon: Compass,
    title: 'Ethical AI',
    description: 'We develop AI systems with strong ethical foundations, ensuring fairness, transparency, and accountability in every decision.'
  },
  {
    id: 2,
    icon: Microscope,
    title: 'Innovation First',
    description: 'Continuous research and development drive us to push the boundaries of what\'s possible with artificial intelligence.'
  },
  {
    id: 3,
    icon: Globe,
    title: 'Global Impact',
    description: 'Our solutions are designed to create positive change across industries and communities worldwide.'
  },
  {
    id: 4,
    icon: Handshake,
    title: 'Partnership',
    description: 'We believe in building long-term relationships with our clients, working together to achieve extraordinary results.'
  },
  {
    id: 5,
    icon: TrendingUp,
    title: 'Excellence',
    description: 'We maintain the highest standards in everything we do, from code quality to customer service.'
  },
  {
    id: 6,
    icon: Shield,
    title: 'Security',
    description: 'Data privacy and security are paramount in our development process and deployment strategies.'
  }
])



// Intersection Observer for fade-in animations
onMounted(() => {
  const observerOptions = {
    root: null,
    rootMargin: '0px',
    threshold: 0.1
  }
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
      }
    })
  }, observerOptions)
  
  document.querySelectorAll('.fade-in').forEach(el => {
    observer.observe(el)
  })
})
</script>

<style scoped>
.about {
  position: relative;
}

.about-hero {
  min-height: 60vh;
  display: flex;
  align-items: center;
  text-align: center;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: var(--space-lg);
  letter-spacing: -0.02em;
}

.hero-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  line-height: 1.6;
  max-width: 600px;
  margin: 0 auto;
}

.mission-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-xxl);
  align-items: center;
}

.mission-content {
  max-width: 500px;
}

.section-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-lg);
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.mission-text {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
  line-height: 1.7;
  margin-bottom: var(--space-md);
}

.mission-visual {
  display: flex;
  justify-content: center;
}

.visual-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-lg);
  max-width: 400px;
}

.visual-item {
  text-align: center;
  padding: var(--space-md);
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  transition: all 0.3s var(--transition-smooth);
}

.visual-item:hover {
  transform: translateY(-4px);
  border-color: var(--color-border-accent);
}

.visual-icon {
  margin-bottom: var(--space-xs);
  display: flex;
  justify-content: center;
}

.visual-text {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  font-weight: 500;
}

.section-header {
  text-align: center;
  margin-bottom: var(--space-xxl);
}

.section-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  max-width: 600px;
  margin: 0 auto;
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--space-lg);
}

.value-card {
  text-align: center;
  padding: var(--space-xl);
}

.value-icon {
  margin-bottom: var(--space-md);
  display: flex;
  justify-content: center;
}

.value-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  margin-bottom: var(--space-sm);
  color: var(--color-text-primary);
}

.value-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
}


.cta-content {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}

.cta-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-md);
}

.cta-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  margin-bottom: var(--space-xl);
  line-height: 1.6;
}

.cta-actions {
  display: flex;
  gap: var(--space-md);
  justify-content: center;
  flex-wrap: wrap;
}

@media (max-width: 768px) {
  .mission-grid {
    grid-template-columns: 1fr;
    gap: var(--space-xl);
    text-align: center;
  }
  
  .visual-grid {
    grid-template-columns: repeat(2, 1fr);
    margin: 0 auto;
  }
  
  .values-grid,
  
  .cta-actions {
    flex-direction: column;
    align-items: center;
  }
  
  .btn-primary,
  .btn-secondary {
    width: 100%;
    max-width: 280px;
  }
}

.fade-in {
  transition-delay: 0.2s;
}

.fade-in:nth-child(2) { transition-delay: 0.4s; }
.fade-in:nth-child(3) { transition-delay: 0.6s; }
.fade-in:nth-child(4) { transition-delay: 0.8s; }
.fade-in:nth-child(5) { transition-delay: 1s; }
.fade-in:nth-child(6) { transition-delay: 1.2s; }
</style>
