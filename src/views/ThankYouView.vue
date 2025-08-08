<template>
  <div class="thank-you">
    <NavBar />
    
    <!-- Thank You Hero Section -->
    <section class="thank-you-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <div class="success-icon">
            <CheckCircle :size="80" class="text-green-500" />
          </div>
          <h1 class="hero-title">
            Thank You for Your <span class="text-gradient">Interest!</span>
          </h1>
          <p class="hero-description">
            We've received your message and are excited to learn about your AI project. 
            Our team will review your requirements and get back to you within 24 hours.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Next Steps Section -->
    <section class="next-steps section">
      <div class="container">
        <div class="steps-content">
          <h2 class="section-title">What Happens Next?</h2>
          <p class="steps-intro">We'll get back to you within 24 hours with next steps tailored to your project needs.</p>
          
          <div class="steps-timeline">
            <div class="timeline-item fade-in">
              <div class="timeline-marker">
                <Clock :size="20" class="text-blue-500" />
              </div>
              <div class="timeline-content">
                <h3 class="timeline-title">Within 24 Hours</h3>
                <p class="timeline-description">Initial response and project assessment</p>
              </div>
            </div>
            
            <div class="timeline-item fade-in">
              <div class="timeline-marker">
                <Calendar :size="20" class="text-blue-500" />
              </div>
              <div class="timeline-content">
                <h3 class="timeline-title">Within 1 Week</h3>
                <p class="timeline-description">Detailed consultation call scheduled</p>
              </div>
            </div>
            
            <div class="timeline-item fade-in">
              <div class="timeline-marker">
                <FileText :size="20" class="text-blue-500" />
              </div>
              <div class="timeline-content">
                <h3 class="timeline-title">Custom Proposal</h3>
                <p class="timeline-description">Tailored solution with pricing and timeline</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Contact Info Section -->
    <section class="contact-info section">
      <div class="container">
        <div class="quick-contact fade-in">
          <div class="contact-header">
            <h2 class="contact-title">Questions? We're Here to Help</h2>
            <p class="contact-subtitle">Get in touch if you need immediate assistance</p>
          </div>
          
          <div class="contact-options">
            <a href="mailto:ops@kraftmind.com" class="contact-option">
              <div class="option-icon">
                <Mail :size="20" />
              </div>
              <div class="option-content">
                <span class="option-label">Send us an email</span>
                <span class="option-value">ops@kraftmind.com</span>
              </div>
            </a>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Resources Section -->
    <section class="resources section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">While You Wait</h2>
          <p class="section-description">
            Explore our resources to learn more about AI solutions and how they can benefit your business.
          </p>
        </div>
        
        <div class="resources-grid">
          <div class="resource-card glass-card fade-in">
            <div class="resource-icon text-blue-500">
              <FileText :size="32" />
            </div>
            <h3 class="resource-title">Case Studies</h3>
            <p class="resource-description">
              See how we've helped businesses like yours achieve remarkable results with AI.
            </p>
            <a href="/about" class="resource-link">Learn More</a>
          </div>
          
          <div class="resource-card glass-card fade-in">
            <div class="resource-icon text-blue-500">
              <BookOpen :size="32" />
            </div>
            <h3 class="resource-title">AI Guide</h3>
            <p class="resource-description">
              Download our comprehensive guide to implementing AI in your organization.
            </p>
            <a href="/services" class="resource-link">View Services</a>
          </div>
          
          <div class="resource-card glass-card fade-in">
            <div class="resource-icon text-blue-500">
              <Users :size="32" />
            </div>
            <h3 class="resource-title">Success Stories</h3>
            <p class="resource-description">
              Read testimonials from our satisfied clients and their AI transformation journeys.
            </p>
            <a href="/about" class="resource-link">Read Stories</a>
          </div>
        </div>
      </div>
    </section>
    
    <!-- CTA Section -->
    <section class="final-cta section">
      <div class="container">
        <div class="cta-content glass-card fade-in">
          <h2 class="cta-title">Ready to Continue Exploring?</h2>
          <p class="cta-description">
            Discover more about our AI solutions and how we can transform your business.
          </p>
          <div class="cta-actions">
            <a href="/" class="btn-primary">Back to Home</a>
            <a href="/services" class="btn-secondary">View Services</a>
          </div>
        </div>
      </div>
    </section>
    
    <Footer />
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import NavBar from '@/components/NavBar.vue'
import Footer from '@/components/Footer.vue'
import { CheckCircle, Mail, FileText, BookOpen, Users, Clock, Calendar } from 'lucide-vue-next'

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
.thank-you {
  position: relative;
}

.thank-you-hero {
  min-height: 70vh;
  display: flex;
  align-items: center;
  text-align: center;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.success-icon {
  margin-bottom: var(--space-lg);
  display: flex;
  justify-content: center;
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

.section-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-xl);
  text-align: center;
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.section-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  max-width: 600px;
  margin: 0 auto var(--space-xxl);
  text-align: center;
}

.steps-intro {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  text-align: center;
  margin-bottom: var(--space-xl);
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.steps-timeline {
  max-width: 600px;
  margin: 0 auto;
  position: relative;
}

.steps-timeline::before {
  content: '';
  position: absolute;
  left: 30px;
  top: 60px;
  bottom: 60px;
  width: 2px;
  background: linear-gradient(to bottom, var(--color-accent), var(--color-accent-hover));
  opacity: 0.3;
}

.timeline-item {
  display: flex;
  gap: var(--space-lg);
  align-items: flex-start;
  margin-bottom: var(--space-xl);
  position: relative;
}

.timeline-item:last-child {
  margin-bottom: 0;
}

.timeline-marker {
  width: 60px;
  height: 60px;
  background: var(--color-primary-bg);
  border: 2px solid var(--color-accent);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  position: relative;
  z-index: 1;
}

.timeline-content {
  flex: 1;
  padding-top: var(--space-sm);
}

.timeline-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-xs);
}

.timeline-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
}

.contact-info {
  background: var(--color-secondary-bg);
}

.quick-contact {
  max-width: 500px;
  margin: 0 auto;
  text-align: center;
}

.contact-header {
  margin-bottom: var(--space-xl);
}

.contact-title {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  margin-bottom: var(--space-sm);
  color: var(--color-text-primary);
}

.contact-subtitle {
  color: var(--color-text-secondary);
  font-size: var(--font-size-base);
}

.contact-options {
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

.contact-option {
  display: flex;
  align-items: center;
  gap: var(--space-md);
  padding: var(--space-lg);
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-md);
  text-decoration: none;
  transition: all 0.3s var(--transition-smooth);
  text-align: left;
}

.contact-option:hover {
  transform: translateY(-2px);
  border-color: var(--color-border-accent);
  box-shadow: 0 8px 32px rgba(0, 164, 255, 0.1);
}

.option-icon {
  width: 50px;
  height: 50px;
  background: var(--color-accent);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  flex-shrink: 0;
}

.option-content {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.option-label {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  font-weight: 500;
}

.option-value {
  font-size: var(--font-size-base);
  color: var(--color-text-primary);
  font-weight: 600;
}

.resources-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-lg);
}

.resource-card {
  padding: var(--space-xl);
  text-align: center;
  transition: all 0.3s var(--transition-smooth);
}

.resource-card:hover {
  transform: translateY(-4px);
}

.resource-icon {
  margin-bottom: var(--space-md);
  display: flex;
  justify-content: center;
}

.resource-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.resource-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-md);
}

.resource-link {
  color: var(--color-accent);
  text-decoration: none;
  font-weight: 600;
  font-size: var(--font-size-sm);
  transition: color 0.3s var(--transition-smooth);
}

.resource-link:hover {
  color: var(--color-accent-hover);
}

.final-cta {
  background: var(--color-secondary-bg);
}

.cta-content {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
  padding: var(--space-xxl);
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
  .resources-grid {
    grid-template-columns: 1fr;
  }
  
  .steps-timeline::before {
    left: 20px;
  }
  
  .timeline-marker {
    width: 40px;
    height: 40px;
  }
  
  .timeline-item {
    gap: var(--space-md);
  }
  
  .quick-contact {
    max-width: 100%;
    padding: 0 var(--space-sm);
  }
  
  .contact-option {
    padding: var(--space-md);
  }
  
  .option-icon {
    width: 40px;
    height: 40px;
  }
  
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