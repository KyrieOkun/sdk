<template>
  <div class="services">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="services-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            Our <span class="text-gradient">AI Solutions</span>
          </h1>
          <p class="hero-description">
            Comprehensive artificial intelligence services designed to transform your business operations 
            and unlock new possibilities for growth and innovation.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Main Services -->
    <section class="main-services section">
      <div class="container">
        <div class="services-grid">
          <div class="service-card glass-card fade-in" v-for="service in mainServices" :key="service.id">
            <div class="service-header">
              <div class="service-icon text-blue-500">
                <component :is="service.icon" :size="48" />
              </div>
              <div class="service-badge">{{ service.badge }}</div>
            </div>
            <h3 class="service-title">{{ service.title }}</h3>
            <p class="service-description">{{ service.description }}</p>
            <div class="service-features">
              <h4 class="features-title">Key Features:</h4>
              <ul class="features-list">
                <li v-for="feature in service.features" :key="feature">{{ feature }}</li>
              </ul>
            </div>
            <div class="service-benefits">
              <h4 class="benefits-title">Benefits:</h4>
              <ul class="benefits-list">
                <li v-for="benefit in service.benefits" :key="benefit">{{ benefit }}</li>
              </ul>
            </div>
            <div class="service-footer">
              <div class="service-pricing">{{ service.pricing }}</div>
              <a href="/contact#contact-form" class="btn-primary service-cta">Get Started</a>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Industry Solutions -->
    <section class="industry-solutions section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Industry-Specific Solutions</h2>
          <p class="section-description">
            Tailored AI solutions designed for your industry's unique challenges and opportunities.
          </p>
        </div>
        
        <div class="industry-grid">
          <div class="industry-card glass-card fade-in" v-for="industry in industries" :key="industry.id">
            <div class="industry-icon text-blue-500">
              <component :is="industry.icon" :size="48" />
            </div>
            <h3 class="industry-title">{{ industry.title }}</h3>
            <p class="industry-description">{{ industry.description }}</p>
            <div class="industry-use-cases">
              <span class="use-case" v-for="useCase in industry.useCases" :key="useCase">{{ useCase }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Technology Stack -->
    <section class="tech-stack section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Our Technology Stack</h2>
          <p class="section-description">
            Built on cutting-edge technologies and frameworks for maximum performance and reliability.
          </p>
        </div>
        
        <div class="tech-categories">
          <div class="tech-category fade-in" v-for="category in techStack" :key="category.id">
            <h3 class="category-title">{{ category.title }}</h3>
            <div class="tech-items">
              <div class="tech-item" v-for="tech in category.technologies" :key="tech">
                <span class="tech-name">{{ tech }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Process -->
    <section class="process section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Our Development Process</h2>
          <p class="section-description">
            A proven methodology that ensures successful AI implementation from concept to deployment.
          </p>
        </div>
        
        <div class="process-steps">
          <div class="process-step fade-in" v-for="(step, index) in processSteps" :key="step.id">
            <div class="step-number">{{ index + 1 }}</div>
            <div class="step-content">
              <h3 class="step-title">{{ step.title }}</h3>
              <p class="step-description">{{ step.description }}</p>
              <div class="step-deliverables">
                <strong>Deliverables:</strong>
                <ul>
                  <li v-for="deliverable in step.deliverables" :key="deliverable">{{ deliverable }}</li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- CTA Section -->
    <section class="services-cta section" id="contact">
      <div class="container">
        <div class="cta-content glass-card fade-in">
          <h2 class="cta-title">Ready to Transform Your Business?</h2>
          <p class="cta-description">
            Let's discuss how our AI solutions can accelerate your growth and innovation.
          </p>
          <div class="cta-actions">
            <a href="/contact#contact-form" class="btn-primary">Start Your Project</a>
            <a href="#" class="btn-secondary">Schedule Consultation</a>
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
import { Bot, Building2, Zap, Hospital, DollarSign, ShoppingCart, Factory, Car, BookOpen } from 'lucide-vue-next'

const mainServices = ref([
  {
    id: 1,
    icon: Bot,
    badge: 'Most Popular',
    title: 'Custom AI Agents',
    description: 'Bespoke intelligent agents tailored to your specific business processes and requirements.',
    features: [
      'Custom model training',
      'Domain-specific knowledge integration',
      'Personalized workflows',
      'Multi-language support',
      'Real-time learning capabilities'
    ],
    benefits: [
      'Reduce operational costs by 40%',
      'Improve accuracy by 99.9%',
      'Scale operations instantly',
      '24/7 automated processing'
    ],
    pricing: 'Starting at $249/month'
  },
  {
    id: 2,
    icon: Building2,
    badge: 'Enterprise',
    title: 'Enterprise AI Platform',
    description: 'Comprehensive AI infrastructure designed for large-scale enterprise operations.',
    features: [
      'Multi-department integration',
      'Advanced analytics dashboard',
      'Compliance management',
      'Role-based access control',
      'Enterprise security protocols'
    ],
    benefits: [
      'Unified AI ecosystem',
      'Enhanced decision making',
      'Regulatory compliance',
      'Dedicated support team'
    ],
    pricing: 'Custom pricing'
  }
])

const industries = ref([
  {
    id: 1,
    icon: Hospital,
    title: 'Healthcare',
    description: 'AI-powered solutions for medical diagnosis, patient care, and healthcare management.',
    useCases: ['Medical Imaging', 'Drug Discovery', 'Patient Monitoring', 'Electronic Health Records']
  },
  {
    id: 2,
    icon: DollarSign,
    title: 'Financial Services',
    description: 'Intelligent automation for banking, insurance, and investment management.',
    useCases: ['Fraud Detection', 'Risk Assessment', 'Algorithmic Trading', 'Customer Service']
  },
  {
    id: 3,
    icon: ShoppingCart,
    title: 'E-commerce & Retail',
    description: 'Personalization and optimization solutions for online and offline retail.',
    useCases: ['Recommendation Systems', 'Inventory Management', 'Price Optimization', 'Customer Analytics']
  },
  {
    id: 4,
    icon: Factory,
    title: 'Manufacturing',
    description: 'Smart factory solutions for production optimization and quality control.',
    useCases: ['Predictive Maintenance', 'Quality Control', 'Supply Chain', 'Process Optimization']
  },
  {
    id: 5,
    icon: Car,
    title: 'Transportation',
    description: 'Intelligent systems for logistics, fleet management, and autonomous vehicles.',
    useCases: ['Route Optimization', 'Fleet Management', 'Autonomous Systems', 'Traffic Management']
  },
  {
    id: 6,
    icon: BookOpen,
    title: 'Education',
    description: 'AI-powered learning platforms and educational management systems.',
    useCases: ['Personalized Learning', 'Assessment Systems', 'Content Generation', 'Student Analytics']
  }
])

const techStack = ref([
  {
    id: 1,
    title: 'Machine Learning',
    technologies: ['TensorFlow', 'PyTorch', 'Scikit-learn', 'XGBoost', 'Hugging Face']
  },
  {
    id: 2,
    title: 'Deep Learning',
    technologies: ['Neural Networks', 'Transformers', 'BERT', 'GPT', 'Computer Vision']
  },
  {
    id: 3,
    title: 'Cloud Platforms',
    technologies: ['AWS', 'Google Cloud', 'Microsoft Azure', 'Docker', 'Kubernetes']
  },
  {
    id: 4,
    title: 'Data Processing',
    technologies: ['Apache Spark', 'Hadoop', 'Kafka', 'Redis', 'PostgreSQL']
  },
  {
    id: 5,
    title: 'Programming',
    technologies: ['Python', 'JavaScript', 'Go', 'Rust', 'TypeScript']
  }
])

const processSteps = ref([
  {
    id: 1,
    title: 'Discovery & Analysis',
    description: 'We analyze your business requirements, data sources, and existing systems to design the optimal AI solution.',
    deliverables: ['Requirements document', 'Technical architecture', 'Project roadmap', 'ROI projections']
  },
  {
    id: 2,
    title: 'Data Preparation',
    description: 'Clean, process, and prepare your data for training high-performance AI models.',
    deliverables: ['Data audit report', 'Cleaned datasets', 'Data pipeline setup', 'Quality metrics']
  },
  {
    id: 3,
    title: 'Model Development',
    description: 'Build and train custom AI models tailored to your specific use cases and requirements.',
    deliverables: ['Trained models', 'Performance benchmarks', 'Model documentation', 'Testing results']
  },
  {
    id: 4,
    title: 'Integration & Deployment',
    description: 'Seamlessly integrate AI solutions into your existing systems and deploy to production.',
    deliverables: ['Production deployment', 'API documentation', 'Integration guides', 'Monitoring setup']
  },
  {
    id: 5,
    title: 'Optimization & Support',
    description: 'Continuous monitoring, optimization, and support to ensure peak performance.',
    deliverables: ['Performance reports', 'Optimization updates', 'Support documentation', 'Training materials']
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
.services {
  position: relative;
}

.services-hero {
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

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: var(--space-xl);
}

.service-card {
  display: flex;
  flex-direction: column;
  padding: var(--space-xl);
  position: relative;
}

.service-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: var(--space-md);
}

.service-icon {
  display: flex;
  align-items: center;
}

.service-badge {
  background: linear-gradient(135deg, var(--color-accent), var(--color-accent-hover));
  color: white;
  padding: var(--space-xs) var(--space-sm);
  border-radius: 20px;
  font-size: var(--font-size-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.service-title {
  font-size: var(--font-size-2xl);
  font-weight: 700;
  color: var(--color-text-primary);
  margin-bottom: var(--space-md);
}

.service-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-lg);
}

.service-features,
.service-benefits {
  margin-bottom: var(--space-lg);
}

.features-title,
.benefits-title {
  font-size: var(--font-size-base);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.features-list,
.benefits-list {
  list-style: none;
}

.features-list li,
.benefits-list li {
  color: var(--color-text-secondary);
  margin-bottom: var(--space-xs);
  position: relative;
  padding-left: var(--space-md);
}

.features-list li::before {
  content: '•';
  color: var(--color-accent);
  position: absolute;
  left: 0;
  font-weight: bold;
}

.benefits-list li::before {
  content: '✓';
  color: var(--color-accent);
  position: absolute;
  left: 0;
  font-weight: bold;
}

.service-footer {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-md);
}

.service-pricing {
  font-size: var(--font-size-lg);
  font-weight: 600;
  color: var(--color-accent);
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

.industry-solutions {
  background: var(--color-secondary-bg);
}

.industry-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--space-lg);
}

.industry-card {
  padding: var(--space-xl);
  text-align: center;
}

.industry-icon {
  margin-bottom: var(--space-md);
  display: flex;
  justify-content: center;
}

.industry-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.industry-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-md);
}

.industry-use-cases {
  display: flex;
  gap: var(--space-xs);
  justify-content: center;
  flex-wrap: wrap;
}

.use-case {
  background: var(--color-primary-bg);
  border: 1px solid var(--color-border);
  border-radius: 20px;
  padding: var(--space-xs) var(--space-sm);
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  font-weight: 500;
}

.tech-categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-xl);
}

.tech-category {
  text-align: center;
}

.category-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-lg);
}

.tech-items {
  display: flex;
  gap: var(--space-sm);
  justify-content: center;
  flex-wrap: wrap;
}

.tech-item {
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  padding: var(--space-sm) var(--space-md);
  transition: all 0.3s var(--transition-smooth);
}

.tech-item:hover {
  border-color: var(--color-border-accent);
  transform: translateY(-2px);
}

.tech-name {
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
  font-weight: 500;
}

.process {
  background: var(--color-secondary-bg);
}

.process-steps {
  display: flex;
  flex-direction: column;
  gap: var(--space-xl);
}

.process-step {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: var(--space-lg);
  align-items: flex-start;
}

.step-number {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--color-accent), var(--color-accent-hover));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--font-size-xl);
  font-weight: 700;
  color: white;
}

.step-content {
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-md);
  padding: var(--space-lg);
}

.step-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.step-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-md);
}

.step-deliverables ul {
  list-style: none;
  margin-top: var(--space-sm);
}

.step-deliverables li {
  color: var(--color-text-secondary);
  margin-bottom: var(--space-xs);
  position: relative;
  padding-left: var(--space-md);
}

.step-deliverables li::before {
  content: '→';
  color: var(--color-accent);
  position: absolute;
  left: 0;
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
  .services-grid {
    grid-template-columns: 1fr;
  }
  
  .industry-grid,
  .tech-categories {
    grid-template-columns: 1fr;
  }
  
  .process-step {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .step-number {
    margin: 0 auto;
  }
  
  .service-footer {
    flex-direction: column;
    align-items: stretch;
  }
  
  .service-cta {
    width: 100%;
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