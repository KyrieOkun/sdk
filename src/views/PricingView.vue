<template>
  <div class="pricing">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="pricing-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            Simple, <span class="text-gradient">Transparent Pricing</span>
          </h1>
          <p class="hero-description">
            Choose the plan that fits your needs. Start small and scale as you grow. 
            All plans include our core AI features with no hidden fees.
          </p>
        </div>
      </div>
    </section>
    
    <!-- Pricing Plans -->
    <section class="pricing-plans section">
      <div class="container">
        <div class="pricing-grid">
          <div class="pricing-card glass-card fade-in" v-for="plan in pricingPlans" :key="plan.id" :class="{ 'featured': plan.featured }">
            <div class="plan-header">
              <h3 class="plan-name">{{ plan.name }}</h3>
              <div class="plan-price">
                <span class="currency">$</span>
                <span class="amount">{{ plan.price }}</span>
                <span class="period">/{{ plan.period }}</span>
              </div>
              <p class="plan-description">{{ plan.description }}</p>
            </div>
            <div class="plan-features">
              <ul>
                <li v-for="feature in plan.features" :key="feature" :class="{ 'included': feature.included !== false }">
                  {{ feature.included === false ? '✗' : '✓' }} {{ feature.name || feature }}
                </li>
              </ul>
            </div>
            <div class="plan-footer">
              <a href="/contact#contact-form" class="btn-primary plan-cta" :class="{ 'btn-secondary': !plan.featured }">
                {{ plan.ctaText }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Features Comparison -->
    <section class="features-comparison section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Feature Comparison</h2>
          <p class="section-description">
            Compare all features across our pricing plans to find the perfect fit for your needs.
          </p>
        </div>
        
        <div class="comparison-table-wrapper fade-in">
          <table class="comparison-table">
            <thead>
              <tr>
                <th class="feature-header">Features</th>
                <th class="plan-header">Starter</th>
                <th class="plan-header featured-header">Professional</th>
                <th class="plan-header">Enterprise</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="feature in comparisonFeatures" :key="feature.name">
                <td class="feature-name">{{ feature.name }}</td>
                <td class="feature-value">{{ feature.starter }}</td>
                <td class="feature-value featured-col">{{ feature.professional }}</td>
                <td class="feature-value">{{ feature.enterprise }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>
    
    <!-- FAQ -->
    <section class="pricing-faq section">
      <div class="container">
        <div class="section-header fade-in">
          <h2 class="section-title">Pricing FAQ</h2>
          <p class="section-description">
            Common questions about our pricing and billing.
          </p>
        </div>
        
        <div class="faq-list">
          <div class="faq-item glass-card fade-in" v-for="faq in pricingFaqs" :key="faq.id">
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
    
    <!-- CTA Section -->
    <section class="pricing-cta section">
      <div class="container">
        <div class="cta-content glass-card fade-in">
          <h2 class="cta-title">Ready to Get Started?</h2>
          <p class="cta-description">
            Join hundreds of companies that trust KraftMind to power their AI automation.
          </p>
          <div class="cta-actions">
            <a href="/contact#contact-form" class="btn-primary">Start Free Consultation</a>
            <a href="/services" class="btn-secondary">View All Services</a>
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

const pricingPlans = ref([
  {
    id: 1,
    name: 'Starter',
    price: '249',
    period: 'month',
    description: 'Perfect for small businesses exploring AI automation.',
    features: [
      'Up to 2 AI agents',
      '10,000 monthly operations',
      'Basic analytics dashboard',
      'Email support',
      'Standard integrations'
    ],
    ctaText: 'Start Free Trial'
  },
  {
    id: 2,
    name: 'Professional',
    price: '750',
    period: 'month',
    description: 'Ideal for growing companies with complex AI needs.',
    featured: true,
    features: [
      'Up to 10 AI agents',
      '100,000 monthly operations',
      'Advanced analytics',
      'Priority support',
      'Custom integrations',
      'Multi-language support',
      'Advanced security'
    ],
    ctaText: 'Get Started'
  },
  {
    id: 3,
    name: 'Enterprise',
    price: 'Custom',
    period: 'contact us',
    description: 'Comprehensive AI platform for large organizations.',
    features: [
      'Unlimited AI agents',
      'Unlimited operations',
      'White-label solutions',
      'Dedicated support team',
      'Custom development',
      'SLA guarantees',
      'Advanced compliance',
      'On-premise deployment'
    ],
    ctaText: 'Contact Sales'
  }
])

const comparisonFeatures = ref([
  { name: 'AI Agents', starter: '2', professional: '10', enterprise: 'Unlimited' },
  { name: 'Monthly Operations', starter: '10K', professional: '100K', enterprise: 'Unlimited' },
  { name: 'Analytics Dashboard', starter: '✓', professional: '✓', enterprise: '✓' },
  { name: 'Email Support', starter: '✓', professional: '✓', enterprise: '✓' },
  { name: 'Priority Support', starter: '✗', professional: '✓', enterprise: '✓' },
  { name: 'Custom Integrations', starter: '✗', professional: '✓', enterprise: '✓' },
  { name: 'Multi-language Support', starter: '✗', professional: '✓', enterprise: '✓' },
  { name: 'Advanced Security', starter: '✗', professional: '✓', enterprise: '✓' },
  { name: 'Dedicated Support Team', starter: '✗', professional: '✗', enterprise: '✓' },
  { name: 'SLA Guarantees', starter: '✗', professional: '✗', enterprise: '✓' },
  { name: 'On-premise Deployment', starter: '✗', professional: '✗', enterprise: '✓' }
])

const pricingFaqs = ref([
  {
    id: 1,
    question: 'Can I change my plan anytime?',
    answer: 'Yes, you can upgrade or downgrade your plan at any time. Changes will be reflected in your next billing cycle.',
    open: false
  },
  {
    id: 2,
    question: 'Is there a free trial available?',
    answer: 'Yes, we offer a 14-day free trial for all our plans. No credit card required to get started.',
    open: false
  },
  {
    id: 3,
    question: 'What happens if I exceed my monthly operations?',
    answer: 'You will be notified when approaching your limit. Additional operations are charged at $0.01 per operation.',
    open: false
  },
  {
    id: 4,
    question: 'Do you offer annual discounts?',
    answer: 'Yes, annual subscribers save 20% compared to monthly billing. Contact us for custom enterprise annual rates.',
    open: false
  },
  {
    id: 5,
    question: 'What payment methods do you accept?',
    answer: 'We accept all major credit cards, PayPal, and bank transfers for enterprise customers.',
    open: false
  }
])

const toggleFaq = (id) => {
  const faq = pricingFaqs.value.find(f => f.id === id)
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
.pricing {
  position: relative;
}

.pricing-hero {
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

.section-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-md);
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

.section-header {
  text-align: center;
  margin-bottom: var(--space-xxl);
}

.pricing-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: var(--space-lg);
}

.pricing-card {
  padding: var(--space-xl);
  text-align: center;
  position: relative;
  transition: all 0.3s var(--transition-smooth);
}

.pricing-card.featured {
  border-color: var(--color-accent);
  transform: scale(1.05);
}

.pricing-card.featured::before {
  content: 'Most Popular';
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  background: linear-gradient(135deg, var(--color-accent), var(--color-accent-hover));
  color: white;
  padding: var(--space-xs) var(--space-md);
  border-radius: 20px;
  font-size: var(--font-size-sm);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.plan-header {
  margin-bottom: var(--space-xl);
}

.plan-name {
  font-size: var(--font-size-xl);
  font-weight: 700;
  color: var(--color-text-primary);
  margin-bottom: var(--space-sm);
}

.plan-price {
  display: flex;
  align-items: baseline;
  justify-content: center;
  margin-bottom: var(--space-md);
}

.currency {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-accent);
}

.amount {
  font-size: clamp(2.5rem, 4vw, 3.5rem);
  font-weight: 700;
  color: var(--color-accent);
}

.period {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
  margin-left: var(--space-xs);
}

.plan-description {
  color: var(--color-text-secondary);
  line-height: 1.5;
}

.plan-features {
  margin-bottom: var(--space-xl);
}

.plan-features ul {
  list-style: none;
  text-align: left;
}

.plan-features li {
  color: var(--color-text-secondary);
  margin-bottom: var(--space-sm);
  padding-left: var(--space-md);
  position: relative;
}

.plan-features li.included::before {
  content: '✓';
  color: var(--color-accent);
  position: absolute;
  left: 0;
  font-weight: bold;
}

.plan-features li:not(.included)::before {
  content: '✗';
  color: #666;
  position: absolute;
  left: 0;
}

.plan-cta {
  width: 100%;
}

.features-comparison {
  background: var(--color-secondary-bg);
}

.comparison-table-wrapper {
  overflow-x: auto;
  border-radius: var(--border-radius-md);
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
}

.comparison-table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--font-size-sm);
}

.comparison-table th,
.comparison-table td {
  padding: var(--space-md);
  text-align: left;
  border-bottom: 1px solid var(--color-border);
}

.feature-header {
  background: var(--color-primary-bg);
  font-weight: 600;
  color: var(--color-text-primary);
}

.comparison-table .plan-header {
  background: var(--color-primary-bg);
  font-weight: 600;
  color: var(--color-text-primary);
  text-align: center;
}

.featured-header {
  background: var(--color-accent);
  color: white;
}

.feature-name {
  font-weight: 500;
  color: var(--color-text-primary);
}

.feature-value {
  text-align: center;
  color: var(--color-text-secondary);
}

.featured-col {
  background: rgba(0, 164, 255, 0.05);
  font-weight: 500;
}

.pricing-faq {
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
  .pricing-grid {
    grid-template-columns: 1fr;
  }
  
  .pricing-card.featured {
    transform: none;
  }
  
  .comparison-table-wrapper {
    font-size: var(--font-size-xs);
  }
  
  .comparison-table th,
  .comparison-table td {
    padding: var(--space-sm);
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