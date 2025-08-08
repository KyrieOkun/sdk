<template>
  <div class="privacy-policy">
    <NavBar />
    
    <!-- Hero Section -->
    <section class="policy-hero section-lg">
      <div class="container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">Privacy Policy</h1>
          <p class="hero-description">
            Your privacy is important to us. This policy explains how KraftMind collects, 
            uses, and protects your personal information.
          </p>
          <p class="last-updated">Last updated: January 15, 2025</p>
        </div>
      </div>
    </section>
    
    <!-- Policy Content -->
    <section class="policy-content section">
      <div class="container">
        <div class="content-wrapper">
          <div class="policy-section fade-in">
            <h2>1. Information We Collect</h2>
            <h3>Personal Information</h3>
            <p>When you interact with our services, we may collect:</p>
            <ul>
              <li>Name, email address, and contact information</li>
              <li>Company name and business information</li>
              <li>Project requirements and technical specifications</li>
              <li>Payment and billing information</li>
            </ul>
            
            <h3>Technical Information</h3>
            <p>We automatically collect certain technical information:</p>
            <ul>
              <li>Device information (IP address, browser type, operating system)</li>
              <li>Usage data (pages visited, time spent, click patterns)</li>
              <li>Cookies and similar tracking technologies</li>
            </ul>
          </div>

          <div class="policy-section fade-in">
            <h2>2. How We Use Your Information</h2>
            <p>We use the collected information to:</p>
            <ul>
              <li>Provide and improve our AI solutions and services</li>
              <li>Communicate with you about projects and updates</li>
              <li>Process payments and manage billing</li>
              <li>Analyze usage patterns to enhance user experience</li>
              <li>Comply with legal obligations and protect our rights</li>
            </ul>
          </div>

          <div class="policy-section fade-in">
            <h2>3. Data Security</h2>
            <p>We implement industry-standard security measures:</p>
            <ul>
              <li>Encryption of data in transit and at rest</li>
              <li>Regular security audits and penetration testing</li>
              <li>Access controls and employee training</li>
              <li>Secure data centers with physical security</li>
            </ul>
          </div>

          <div class="policy-section fade-in">
            <h2>4. Data Sharing</h2>
            <p>We do not sell your personal information. We may share data with:</p>
            <ul>
              <li>Service providers who help us operate our business</li>
              <li>Legal authorities when required by law</li>
              <li>Business partners with your explicit consent</li>
            </ul>
          </div>

          <div class="policy-section fade-in">
            <h2>5. Your Rights</h2>
            <p>You have the right to:</p>
            <ul>
              <li>Access your personal information</li>
              <li>Correct inaccurate data</li>
              <li>Delete your personal information</li>
              <li>Opt-out of marketing communications</li>
              <li>Data portability where applicable</li>
            </ul>
          </div>

          <div class="policy-section fade-in">
            <h2>6. Cookies Policy</h2>
            <p>We use cookies to enhance your experience:</p>
            <ul>
              <li>Essential cookies for website functionality</li>
              <li>Analytics cookies to understand usage patterns</li>
              <li>Preference cookies to remember your settings</li>
            </ul>
            <p>You can manage cookie preferences through your browser settings.</p>
          </div>

          <div class="policy-section fade-in">
            <h2>7. International Data Transfers</h2>
            <p>Your data may be processed in countries outside your residence. 
               We ensure appropriate safeguards are in place for international transfers.</p>
          </div>

          <div class="policy-section fade-in">
            <h2>8. Children's Privacy</h2>
            <p>Our services are not directed to children under 13. We do not knowingly 
               collect personal information from children under 13.</p>
          </div>

          <div class="policy-section fade-in">
            <h2>9. Updates to This Policy</h2>
            <p>We may update this privacy policy periodically. We will notify you of 
               significant changes via email or website notice.</p>
          </div>

          <div class="policy-section fade-in">
            <h2>10. Contact Us</h2>
            <p>If you have questions about this privacy policy, please contact us:</p>
            <div class="contact-info">
              <p><strong>Email:</strong> <a href="mailto:privacy@kraftmind.com">privacy@kraftmind.com</a></p>
              <p><strong>Address:</strong> 1234 Innovation Drive, Suite 500, San Francisco, CA 94105, USA</p>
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
.privacy-policy {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.policy-hero {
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

.policy-content {
  flex: 1;
}

.content-wrapper {
  max-width: 800px;
  margin: 0 auto;
}

.policy-section {
  margin-bottom: var(--space-xxl);
  padding: var(--space-xl);
  background: var(--color-glass-bg);
  backdrop-filter: blur(8px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-md);
}

.policy-section h2 {
  font-size: var(--font-size-2xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-lg);
  padding-bottom: var(--space-sm);
  border-bottom: 2px solid var(--color-accent);
}

.policy-section h3 {
  font-size: var(--font-size-xl);
  font-weight: 600;
  color: var(--color-text-primary);
  margin: var(--space-lg) 0 var(--space-md);
}

.policy-section p {
  color: var(--color-text-secondary);
  line-height: 1.7;
  margin-bottom: var(--space-md);
}

.policy-section ul {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-md);
  padding-left: var(--space-lg);
}

.policy-section li {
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
  .policy-section {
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