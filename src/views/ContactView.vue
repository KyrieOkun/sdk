<template>
  <div class="contact">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="contact-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            Get in <span class="text-gradient">Touch</span>
          </h1>
          <p class="hero-description">
            Get in touch with our team to discuss your AI automation needs and discover 
            how KraftMind can help you achieve your goals.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Contact Methods -->
    <section class="contact-methods section">
      <div class="container">
        <div class="methods-grid">
          <div class="method-card glass-card fade-in" v-for="method in contactMethods" :key="method.id">
            <div class="method-icon text-blue-500">
              <component :is="method.icon" :size="48" />
            </div>
            <h3 class="method-title">{{ method.title }}</h3>
            <p class="method-description">{{ method.description }}</p>
            <a :href="method.link" class="method-contact">{{ method.contact }}</a>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Contact Form -->
    <section id="contact-form" class="contact-form-section section">
      <div class="container">
        <div class="form-container">
          <div class="form-header fade-in">
            <h2 class="section-title">Start Your Project</h2>
            <p class="section-description">
              Fill out the form below and we'll get back to you within 24 hours.
            </p>
          </div>
          
          <form class="contact-form glass-card fade-in" @submit.prevent="submitForm">
            <div class="form-grid">
              <div class="form-group">
                <label for="firstName" class="form-label">First Name *</label>
                <input 
                  type="text" 
                  id="firstName" 
                  v-model="formData.firstName"
                  class="form-input"
                  required
                >
              </div>
              
              <div class="form-group">
                <label for="lastName" class="form-label">Last Name *</label>
                <input 
                  type="text" 
                  id="lastName" 
                  v-model="formData.lastName"
                  class="form-input"
                  required
                >
              </div>
            </div>
            
            <div class="form-group">
              <label for="email" class="form-label">Email Address *</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email"
                class="form-input"
                required
              >
            </div>
            
            <div class="form-group">
              <label for="company" class="form-label">Company</label>
              <input 
                type="text" 
                id="company" 
                v-model="formData.company"
                class="form-input"
              >
            </div>
            
            <div class="form-group">
              <label for="service" class="form-label">Service Interest *</label>
              <select 
                id="service" 
                v-model="formData.service"
                class="form-input"
                required
              >
                <option value="">Select a service</option>
                <option value="custom-agents">Custom AI Agents</option>
                <option value="enterprise-platform">Enterprise AI Platform</option>
                <option value="rapid-integration">Rapid AI Integration</option>
                <option value="consultation">Consultation Only</option>
                <option value="other">Other</option>
              </select>
            </div>
            
            <div class="form-group">
              <label for="budget" class="form-label">Project Budget</label>
              <select 
                id="budget" 
                v-model="formData.budget"
                class="form-input"
              >
                <option value="">Select budget range</option>
                <option value="under-10k">Under $10,000</option>
                <option value="10k-50k">$10,000 - $50,000</option>
                <option value="50k-100k">$50,000 - $100,000</option>
                <option value="100k-500k">$100,000 - $500,000</option>
                <option value="over-500k">Over $500,000</option>
              </select>
            </div>
            
            <div class="form-group">
              <label for="timeline" class="form-label">Project Timeline</label>
              <select 
                id="timeline" 
                v-model="formData.timeline"
                class="form-input"
              >
                <option value="">Select timeline</option>
                <option value="asap">ASAP</option>
                <option value="1-3-months">1-3 months</option>
                <option value="3-6-months">3-6 months</option>
                <option value="6-12-months">6-12 months</option>
                <option value="planning">Planning phase</option>
              </select>
            </div>
            
            <div class="form-group full-width">
              <label for="message" class="form-label">Project Description *</label>
              <textarea 
                id="message" 
                v-model="formData.message"
                class="form-textarea"
                rows="6"
                placeholder="Tell us about your project, goals, and how AI can help your business..."
                required
              ></textarea>
            </div>
            
            <div class="form-group full-width">
              <div class="checkbox-group">
                <input 
                  type="checkbox" 
                  id="newsletter" 
                  v-model="formData.newsletter"
                  class="form-checkbox"
                >
                <label for="newsletter" class="checkbox-label">
                  Subscribe to our newsletter for AI insights and updates
                </label>
              </div>
            </div>
            
            <div class="form-actions full-width">
              <button type="submit" class="btn-primary submit-btn" :disabled="isSubmitting">
                {{ isSubmitting ? 'Sending...' : 'Send Message' }}
              </button>
              <p class="form-note">
                By submitting this form, you agree to our privacy policy and terms of service.
              </p>
            </div>
          </form>
        </div>
      </div>
    </section>
    
    <!-- FAQ -->
    <section class="faq section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Frequently Asked Questions</h2>
          <p class="section-description">
            Common questions about our services and process.
          </p>
        </div>
        
        <div class="faq-list">
          <div class="faq-item glass-card fade-in" v-for="faq in faqs" :key="faq.id">
            <button class="faq-question" @click="toggleFaq(faq.id)" :class="{ 'active': faq.open }">
              {{ faq.question }}
              <span class="faq-icon">{{ faq.open ? '−' : '+' }}</span>
            </button>
            <div class="faq-answer" :class="{ 'open': faq.open }">
              <p>{{ faq.answer }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <Footer />
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import NavBar from '@/components/NavBar.vue'
import Footer from '@/components/Footer.vue'
import { Mail, MessageCircle, Calendar, FileText } from 'lucide-vue-next'

const isSubmitting = ref(false)
const router = useRouter()

const formData = reactive({
  firstName: '',
  lastName: '',
  email: '',
  company: '',
  service: '',
  budget: '',
  timeline: '',
  message: '',
  newsletter: false
})

const contactMethods = ref([
  {
    id: 1,
    icon: Mail,
    title: 'Email Us',
    description: 'Get in touch via email for detailed discussions.',
    contact: 'ops@kraftmind.com',
    link: 'mailto:ops@kraftmind.com'
  },
  {
    id: 3,
    icon: FileText,
    title: 'Submit Suggestions',
    description: 'Share your ideas and feedback with our team.',
    contact: 'Submit Now',
    link: '#contact-form'
  },
  {
    id: 4,
    icon: Calendar,
    title: 'Schedule Meeting',
    description: 'Book a consultation at your convenience.',
    contact: 'Book Now',
    link: '#'
  }
])


const faqs = ref([
  {
    id: 1,
    question: 'How long does it take to implement an AI solution?',
    answer: 'Implementation time varies depending on complexity. Simple integrations can be deployed in 2-4 weeks, while custom enterprise solutions typically take 3-6 months.',
    open: false
  },
  {
    id: 2,
    question: 'Do you provide ongoing support and maintenance?',
    answer: 'Yes, we offer comprehensive support plans including monitoring, updates, optimization, and technical assistance to ensure your AI solutions perform optimally.',
    open: false
  },
  {
    id: 3,
    question: 'Can you integrate with our existing systems?',
    answer: 'Absolutely. Our AI solutions are designed to integrate seamlessly with popular platforms and can be customized to work with proprietary systems through APIs and custom connectors.',
    open: false
  },
  {
    id: 4,
    question: 'What industries do you serve?',
    answer: 'We serve a wide range of industries including healthcare, finance, e-commerce, manufacturing, transportation, and education. Our solutions are customizable for any industry.',
    open: false
  },
  {
    id: 5,
    question: 'How do you ensure data security and privacy?',
    answer: 'We implement enterprise-grade security measures including encryption, access controls, compliance with GDPR/CCPA, and regular security audits to protect your data.',
    open: false
  }
])

const submitForm = async () => {
  isSubmitting.value = true
  
  // Simulate form submission
  try {
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // Store form data in sessionStorage for potential use in thank you page
    sessionStorage.setItem('submittedFormData', JSON.stringify({
      firstName: formData.firstName,
      lastName: formData.lastName,
      email: formData.email,
      company: formData.company,
      service: formData.service
    }))
    
    // Navigate to thank you page
    router.push('/thank-you')
    
  } catch (error) {
    alert('There was an error sending your message. Please try again.')
    isSubmitting.value = false
  }
}

const toggleFaq = (id) => {
  const faq = faqs.value.find(f => f.id === id)
  if (faq) {
    faq.open = !faq.open
  }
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
.contact {
  position: relative;
}

.contact-hero {
  min-height: 50vh;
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

.methods-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: var(--space-lg);
}

.method-card {
  padding: var(--space-xl);
  text-align: center;
  transition: all 0.3s var(--transition-smooth);
}

.method-card:hover {
  transform: translateY(-4px);
}

.method-icon {
  margin-bottom: var(--space-md);
  display: flex;
  justify-content: center;
}

.method-title {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.method-description {
  color: var(--color-text-secondary);
  margin-bottom: var(--space-md);
  line-height: 1.5;
}

.method-contact {
  color: var(--color-accent);
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s var(--transition-smooth);
}

.method-contact:hover {
  color: var(--color-accent-hover);
}

.contact-form-section {
  background: var(--color-secondary-bg);
}

.form-container {
  max-width: 800px;
  margin: 0 auto;
}

.form-header {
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

.contact-form {
  padding: var(--space-xxl);
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-lg);
}

.form-group {
  margin-bottom: var(--space-lg);
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-label {
  display: block;
  color: var(--color-text-primary);
  font-weight: 500;
  margin-bottom: var(--space-xs);
}

.form-input,
.form-textarea {
  width: 100%;
  background: var(--color-primary-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  padding: var(--space-sm) var(--space-md);
  color: var(--color-text-primary);
  font-family: var(--font-family-body);
  font-size: var(--font-size-base);
  transition: all 0.3s var(--transition-smooth);
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 2px rgba(0, 164, 255, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  line-height: 1.6;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
  gap: var(--space-sm);
}

.form-checkbox {
  width: auto;
  margin-top: 2px;
}

.checkbox-label {
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
  line-height: 1.5;
  cursor: pointer;
}

.form-actions {
  text-align: center;
}

.submit-btn {
  min-width: 200px;
  margin-bottom: var(--space-md);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.form-note {
  font-size: var(--font-size-xs);
  color: var(--color-text-secondary);
  line-height: 1.4;
}

.faq {
  background: var(--color-secondary-bg);
}

.faq-list {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

.faq-item {
  padding: 0;
  overflow: hidden;
}

.faq-question {
  width: 100%;
  background: none;
  border: none;
  padding: var(--space-lg);
  text-align: left;
  color: var(--color-text-primary);
  font-size: var(--font-size-lg);
  font-weight: 600;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s var(--transition-smooth);
}

.faq-question:hover {
  background: var(--color-glass-bg);
}

.faq-icon {
  font-size: var(--font-size-xl);
  color: var(--color-accent);
  transition: transform 0.3s var(--transition-smooth);
}

.faq-question.active .faq-icon {
  transform: rotate(180deg);
}

.faq-answer {
  max-height: 0;
  overflow: hidden;
  transition: all 0.3s var(--transition-smooth);
}

.faq-answer.open {
  max-height: 200px;
}

.faq-answer p {
  padding: 0 var(--space-lg) var(--space-lg);
  color: var(--color-text-secondary);
  line-height: 1.6;
}

.section-header {
  text-align: center;
  margin-bottom: var(--space-xxl);
}

@media (max-width: 768px) {
  .methods-grid {
    grid-template-columns: 1fr;
  }
  
  .form-grid {
    grid-template-columns: 1fr;
  }
  
  .contact-form {
    padding: var(--space-lg);
  }
  
  .submit-btn {
    width: 100%;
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