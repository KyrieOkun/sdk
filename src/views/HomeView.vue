<template>
  <div class="home">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            Build the Future with
            <span class="text-gradient">Intelligent Agents</span>
          </h1>
          <p class="hero-description">
            Empowering businesses with cutting-edge AI agents that think, learn, and deliver exceptional results.
            Transform your operations with our advanced artificial intelligence solutions.
          </p>
          <div class="hero-actions">
            <a href="#services" class="btn-primary">Explore Solutions</a>
            <a href="#about" class="btn-secondary">Learn More</a>
          </div>
        </div>
        
        <div class="hero-visual fade-in">
          <div class="floating-elements">
            <div class="floating-card" v-for="n in 6" :key="n" :style="getFloatingStyle(n)">
              <div class="card-content">
                <div class="card-icon text-blue-500">
                  <component :is="getCardIcon(n)" :size="24" />
                </div>
                <div class="card-text">{{ getCardText(n) }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Features Section -->
    <section id="about" class="features section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Why Choose KraftMind?</h2>
          <p class="section-description">
            Our cutting-edge AI solutions deliver measurable results through innovation, expertise, and commitment to excellence.
          </p>
        </div>
        
        <div class="features-grid">
          <div class="feature-card glass-card fade-in" v-for="feature in features" :key="feature.id">
            <div class="feature-icon text-blue-500">
              <component :is="feature.icon" :size="48" />
            </div>
            <h3 class="feature-title">{{ feature.title }}</h3>
            <p class="feature-description">{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Services Section -->
    <section id="services" class="services section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Our Solutions</h2>
          <p class="section-description">
            Comprehensive AI agent services tailored to accelerate your business growth.
          </p>
        </div>
        
        <div class="services-grid">
          <div class="service-card glass-card fade-in" v-for="service in services" :key="service.id">
            <div class="service-header">
              <div class="service-icon text-blue-500">
                <component :is="service.icon" :size="32" />
              </div>
              <h3 class="service-title">{{ service.title }}</h3>
            </div>
            <p class="service-description">{{ service.description }}</p>
            <ul class="service-features">
              <li v-for="feature in service.features" :key="feature">{{ feature }}</li>
            </ul>
            <a href="/contact#contact-form" class="service-cta btn-secondary">Get Started</a>
          </div>
        </div>
      </div>
    </section>
    
    <!-- CTA Section -->
    <section id="contact" class="cta section">
      <div class="container">
        <div class="cta-content glass-card fade-in">
          <h2 class="cta-title">Ready to Transform Your Business?</h2>
          <p class="cta-description">
            Join industry leaders who trust KraftMind to deliver intelligent automation solutions.
          </p>
          <div class="cta-actions">
            <a href="/contact#contact-form" class="btn-primary">Start Your Journey</a>
            <a href="#" class="btn-secondary">Schedule Demo</a>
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
import { Brain, Zap, Shield, Target, RotateCcw, TrendingUp, Bot, Briefcase, Rocket, Database, Gauge, BarChart3 } from 'lucide-vue-next'

const features = ref([
  {
    id: 1,
    icon: Brain,
    title: 'Advanced Learning',
    description: 'Our AI agents continuously learn and adapt to your business needs, becoming more efficient over time.'
  },
  {
    id: 2,
    icon: Zap,
    title: 'Lightning Fast',
    description: 'Process thousands of tasks simultaneously with sub-second response times.'
  },
  {
    id: 3,
    icon: Shield,
    title: 'Enterprise Security',
    description: 'Military-grade encryption and compliance with global data protection standards.'
  },
  {
    id: 4,
    icon: Target,
    title: 'Precision Accuracy',
    description: 'Achieve 99.9% accuracy in task execution with our advanced AI models.'
  },
  {
    id: 5,
    icon: RotateCcw,
    title: 'Seamless Integration',
    description: 'Plug into your existing systems with our comprehensive API ecosystem.'
  },
  {
    id: 6,
    icon: TrendingUp,
    title: 'Scalable Growth',
    description: 'Scale from hundreds to millions of operations without performance degradation.'
  }
])

const services = ref([
  {
    id: 1,
    icon: Bot,
    title: 'Custom AI Agents',
    description: 'Bespoke intelligent agents designed specifically for your business processes.',
    features: ['Custom Model Training', 'Domain-Specific Knowledge', 'Personalized Workflows', '24/7 Support']
  },
  {
    id: 2,
    icon: Briefcase,
    title: 'Enterprise Solutions',
    description: 'Comprehensive AI automation for large-scale enterprise operations.',
    features: ['Multi-Department Integration', 'Advanced Analytics', 'Compliance Management', 'Dedicated Account Manager']
  },
  {
    id: 3,
    icon: Rocket,
    title: 'Rapid Deployment',
    description: 'Get your AI agents up and running in days, not months.',
    features: ['Quick Setup', 'Pre-trained Models', 'Instant Onboarding', 'Performance Monitoring']
  }
])


const getFloatingStyle = (index) => {
  const positions = [
    { top: '20%', left: '10%', delay: '0s' },
    { top: '10%', right: '20%', delay: '0.2s' },
    { bottom: '30%', left: '5%', delay: '0.4s' },
    { bottom: '20%', right: '10%', delay: '0.6s' },
    { top: '50%', left: '15%', delay: '0.8s' },
    { bottom: '40%', right: '25%', delay: '1s' }
  ]
  
  return {
    ...positions[index - 1],
    animationDelay: positions[index - 1].delay
  }
}

const getCardIcon = (index) => {
  const icons = [Bot, Zap, Brain, Target, Shield, BarChart3]
  return icons[index - 1]
}

const getCardText = (index) => {
  const texts = ['AI Agent', 'Fast Processing', 'Smart Learning', 'Precision', 'Secure', 'Analytics']
  return texts[index - 1]
}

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
.home {
  position: relative;
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
}

.hero-content {
  max-width: 600px;
  z-index: 2;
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
  margin-bottom: var(--space-xl);
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: var(--space-md);
  flex-wrap: wrap;
}

.hero-visual {
  position: absolute;
  top: 0;
  right: 0;
  width: 50%;
  height: 100%;
  z-index: 1;
}

.floating-elements {
  position: relative;
  width: 100%;
  height: 100%;
}

.floating-card {
  position: absolute;
  width: 120px;
  height: 80px;
  background: var(--color-glass-bg);
  backdrop-filter: blur(12px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  animation: float 6s ease-in-out infinite;
}

.floating-card:nth-child(2n) {
  animation-direction: reverse;
}

.card-content {
  text-align: center;
}

.card-icon {
  margin-bottom: var(--space-xs);
  display: flex;
  justify-content: center;
}

.card-text {
  font-size: var(--font-size-xs);
  color: var(--color-text-secondary);
  font-weight: 500;
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  25% { transform: translateY(-20px) rotate(1deg); }
  50% { transform: translateY(-10px) rotate(-1deg); }
  75% { transform: translateY(-15px) rotate(0.5deg); }
}

.section-header {
  text-align: center;
  margin-bottom: var(--space-xxl);
}

.section-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-md);
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.section-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  max-width: 600px;
  margin: 0 auto;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--space-lg);
}

.feature-card {
  text-align: center;
}

.feature-icon {
  margin-bottom: var(--space-md);
}

.feature-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  margin-bottom: var(--space-sm);
  color: var(--color-text-primary);
}

.feature-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--space-lg);
}

.service-card {
  display: flex;
  flex-direction: column;
}

.service-header {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
}

.service-icon {
  display: flex;
  align-items: center;
}

.service-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
}

.service-description {
  color: var(--color-text-secondary);
  margin-bottom: var(--space-md);
  line-height: 1.6;
}

.service-features {
  list-style: none;
  margin-bottom: var(--space-lg);
  flex-grow: 1;
}

.service-features li {
  padding: var(--space-xs) 0;
  color: var(--color-text-secondary);
  position: relative;
  padding-left: var(--space-md);
}

.service-features li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--color-accent);
  font-weight: bold;
}

.service-cta {
  margin-top: auto;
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
  .hero-visual {
    display: none;
  }
  
  .hero-content {
    max-width: 100%;
  }
  
  .features-grid,
  .services-grid {
    grid-template-columns: 1fr;
  }
  
  .hero-actions,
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
