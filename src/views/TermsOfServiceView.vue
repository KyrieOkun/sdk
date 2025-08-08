<template>
  <div class="terms-of-service">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="terms-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">Terms of Service</h1>
          <p class="hero-description">
            These terms govern your use of KraftMind's AI solutions and services. 
            Please read them carefully before using our platform.
          </p>
          <p class="last-updated">Last updated: January 15, 2025</p>
        </div>
      </div>
    </section>
    
    <!-- Terms Content -->
    <section class="terms-content section">
      <div class="container">
        <div class="content-wrapper">
          <div class="terms-section fade-in">
            <h2>1. Acceptance of Terms</h2>
            <p>By accessing and using KraftMind's services, you agree to be bound by these Terms of Service and all applicable laws and regulations. If you do not agree with any of these terms, you are prohibited from using our services.</p>
          </div>

          <div class="terms-section fade-in">
            <h2>2. Service Description</h2>
            <p>KraftMind provides AI-powered solutions including:</p>
            <ul>
              <li>Custom AI agent development and deployment</li>
              <li>Enterprise AI platform integration</li>
              <li>AI consulting and implementation services</li>
              <li>Ongoing support and maintenance</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>3. User Obligations</h2>
            <p>You agree to:</p>
            <ul>
              <li>Provide accurate and complete information</li>
              <li>Use our services for lawful purposes only</li>
              <li>Maintain the security of your account credentials</li>
              <li>Comply with all applicable laws and regulations</li>
              <li>Respect intellectual property rights</li>
              <li>Not interfere with or disrupt our services</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>4. Payment Terms</h2>
            <h3>Billing</h3>
            <ul>
              <li>All fees are due and payable in advance</li>
              <li>Invoices must be paid within 30 days of receipt</li>
              <li>Late payments may incur additional charges</li>
              <li>Pricing is subject to change with 30 days notice</li>
            </ul>
            
            <h3>Refunds</h3>
            <p>Refunds are provided at our discretion and typically only for unused prepaid services within 30 days of purchase.</p>
          </div>

          <div class="terms-section fade-in">
            <h2>5. Intellectual Property</h2>
            <h3>Our Rights</h3>
            <p>KraftMind retains all rights to our proprietary technology, software, and methodologies.</p>
            
            <h3>Your Rights</h3>
            <p>You retain ownership of your data and content. We may use anonymized, aggregated data to improve our services.</p>
            
            <h3>License Grant</h3>
            <p>We grant you a limited, non-exclusive license to use our services according to these terms.</p>
          </div>

          <div class="terms-section fade-in">
            <h2>6. Data and Privacy</h2>
            <ul>
              <li>Your data remains your property</li>
              <li>We implement industry-standard security measures</li>
              <li>Data processing is governed by our Privacy Policy</li>
              <li>We may retain data as required by law or for business purposes</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>7. Service Availability</h2>
            <p>While we strive for 99.9% uptime, we cannot guarantee uninterrupted service. We may perform maintenance that temporarily affects availability.</p>
            
            <h3>Service Level Agreement (SLA)</h3>
            <ul>
              <li>Enterprise customers receive priority support</li>
              <li>Response times vary by support tier</li>
              <li>Critical issues are addressed within 24 hours</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>8. Limitation of Liability</h2>
            <p>To the maximum extent permitted by law:</p>
            <ul>
              <li>Our liability is limited to the amount paid for services</li>
              <li>We are not liable for indirect, incidental, or consequential damages</li>
              <li>You agree to indemnify us against claims arising from your use of our services</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>9. Termination</h2>
            <h3>By You</h3>
            <p>You may terminate your account at any time with 30 days written notice.</p>
            
            <h3>By Us</h3>
            <p>We may suspend or terminate services for:</p>
            <ul>
              <li>Violation of these terms</li>
              <li>Non-payment of fees</li>
              <li>Illegal or harmful activities</li>
              <li>Business reasons with 60 days notice</li>
            </ul>
          </div>

          <div class="terms-section fade-in">
            <h2>10. Governing Law</h2>
            <p>These terms are governed by the laws of California, USA. Any disputes will be resolved through binding arbitration in San Francisco, California.</p>
          </div>

          <div class="terms-section fade-in">
            <h2>11. Changes to Terms</h2>
            <p>We may modify these terms at any time. Material changes will be communicated via email or website notice at least 30 days in advance.</p>
          </div>

          <div class="terms-section fade-in">
            <h2>12. Contact Information</h2>
            <p>For questions about these terms, please contact us:</p>
            <div class="contact-info">
              <p><strong>Email:</strong> <a href="mailto:legal@kraftmind.com">legal@kraftmind.com</a></p>
              <p><strong>Address:</strong> 1234 Innovation Drive, Suite 500, San Francisco, CA 94105, USA</p>
              <p><strong>Phone:</strong> +1 (415) 555-0123</p>
            </div>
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
.terms-of-service {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.terms-hero {
  min-height: 40vh;
  display: flex;
  align-items: center;
  text-align: center;
  background: var(--color-secondary-bg);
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
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-description {
  font-size: var(--font-size-lg);
  color: var(--color-text-secondary);
  line-height: 1.6;
  max-width: 600px;
  margin: 0 auto var(--space-md);
}

.last-updated {
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
  font-style: italic;
}

.terms-content {
  flex: 1;
}

.content-wrapper {
  max-width: 800px;
  margin: 0 auto;
}

.terms-section {
  margin-bottom: var(--space-xxl);
  padding: var(--space-xl);
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-md);
}

.terms-section h2 {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-lg);
  padding-bottom: var(--space-sm);
  border-bottom: 2px solid var(--color-accent);
}

.terms-section h3 {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin: var(--space-lg) 0 var(--space-md);
}

.terms-section p {
  color: var(--color-text-secondary);
  line-height: 1.7;
  margin-bottom: var(--space-md);
}

.terms-section ul {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-md);
  padding-left: var(--space-lg);
}

.terms-section li {
  margin-bottom: var(--space-xs);
}

.contact-info {
  background: var(--color-primary-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  padding: var(--space-lg);
  margin-top: var(--space-md);
}

.contact-info p {
  margin-bottom: var(--space-sm);
}

.contact-info a {
  color: var(--color-accent);
  text-decoration: none;
}

.contact-info a:hover {
  text-decoration: underline;
}

@media (max-width: 768px) {
  .terms-section {
    padding: var(--space-lg);
  }
  
  .content-wrapper {
    padding: 0 var(--space-md);
  }
}

.fade-in {
  transition-delay: 0.2s;
}

.fade-in:nth-child(2) { transition-delay: 0.4s; }
.fade-in:nth-child(3) { transition-delay: 0.6s; }
.fade-in:nth-child(4) { transition-delay: 0.8s; }
.fade-in:nth-child(5) { transition-delay: 1s; }
</style> 