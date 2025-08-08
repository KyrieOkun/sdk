<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <!-- Company Info -->
        <div class="footer-section company-info">
          <div class="footer-logo">
            <div class="logo-icon">
              <Cpu />
            </div>
            <span class="logo-text">KraftMind</span>
          </div>
          <p class="company-description">
            Transforming businesses with cutting-edge AI solutions. 
            Custom AI agents and intelligent automation for the future.
          </p>
        </div>

        <!-- Quick Links -->
        <div class="footer-section">
          <h3 class="footer-title">Quick Links</h3>
          <ul class="footer-links">
            <li><router-link to="/">Home</router-link></li>
            <li><router-link to="/about">About Us</router-link></li>
            <li><router-link to="/services">Services</router-link></li>
            <li><router-link to="/pricing">Pricing</router-link></li>
            <li><router-link to="/contact">Contact</router-link></li>
          </ul>
        </div>

        <!-- Services -->
        <div class="footer-section">
          <h3 class="footer-title">Services</h3>
          <ul class="footer-links">
            <li><a href="/services">Custom AI Agents</a></li>
            <li><a href="/services">Enterprise Solutions</a></li>
            <li><a href="/services">AI Integration</a></li>
            <li><a href="/services">Consulting</a></li>
            <li><a href="/pricing">View Pricing</a></li>
          </ul>
        </div>

        <!-- Contact -->
        <div class="footer-section">
          <h3 class="footer-title">Contact</h3>
          <div class="contact-info">
            <p class="contact-item">
              <Mail :size="16" />
              <a href="mailto:ops@kraftmind.com">ops@kraftmind.com</a>
            </p>
            <p class="contact-item">
              <Globe :size="16" />
              <span>kraftmind.com</span>
            </p>
            <p class="contact-item">
              <Clock :size="16" />
              <span>Mon-Fri 9AM-6PM PST</span>
            </p>
          </div>
          
          <!-- Social Media -->
          <div class="social-links">
            <a href="#" class="social-link" aria-label="LinkedIn">
              <Linkedin :size="20" />
            </a>
            <a href="#" class="social-link" aria-label="Twitter">
              <Twitter :size="20" />
            </a>
            <a href="#" class="social-link" aria-label="GitHub">
              <Github :size="20" />
            </a>
          </div>
        </div>
      </div>

      <!-- Footer Bottom -->
      <div class="footer-bottom">
        <div class="footer-bottom-content">
          <p class="copyright">
            © 2025 KraftMind. All rights reserved.
          </p>
          <div class="legal-links">
            <router-link to="/privacy-policy">Privacy Policy</router-link>
            <router-link to="/terms-of-service">Terms of Service</router-link>
            <a href="/contact">Cookie Policy</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { Cpu, Mail, Globe, Clock, Linkedin, Twitter, Github } from 'lucide-vue-next'
</script>

<style scoped>
.footer {
  background: var(--color-primary-bg);
  border-top: 1px solid var(--color-border);
  padding: var(--space-section) 0 var(--space-lg);
  margin-top: auto;
}

.footer-content {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: var(--space-xxl);
  margin-bottom: var(--space-xxl);
}

.footer-section {
  display: flex;
  flex-direction: column;
}

.company-info {
  max-width: 300px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
}

.logo-icon {
  width: 32px;
  height: 32px;
  color: var(--color-accent);
}

.logo-text {
  font-size: var(--font-size-xl);
  font-weight: 700;
  color: var(--color-text-primary);
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.company-description {
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-lg);
}

.footer-title {
  font-size: var(--font-size-lg);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-lg);
}

.footer-links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: var(--space-sm);
}

.footer-links a {
  color: var(--color-text-secondary);
  text-decoration: none;
  transition: color 0.3s var(--transition-smooth);
  font-size: var(--font-size-sm);
}

.footer-links a:hover {
  color: var(--color-accent);
}

.contact-info {
  margin-bottom: var(--space-lg);
}

.contact-item {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
  margin-bottom: var(--space-sm);
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
}

.contact-item a {
  color: var(--color-text-secondary);
  text-decoration: none;
  transition: color 0.3s var(--transition-smooth);
}

.contact-item a:hover {
  color: var(--color-accent);
}

.social-links {
  display: flex;
  gap: var(--space-md);
}

.social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: var(--color-glass-bg);
  border: 1px solid var(--color-border);
  border-radius: 50%;
  color: var(--color-text-secondary);
  text-decoration: none;
  transition: all 0.3s var(--transition-smooth);
}

.social-link:hover {
  color: var(--color-accent);
  border-color: var(--color-accent);
  transform: translateY(-2px);
}

.footer-bottom {
  border-top: 1px solid var(--color-border);
  padding-top: var(--space-lg);
}

.footer-bottom-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-md);
}

.copyright {
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
}

.legal-links {
  display: flex;
  gap: var(--space-lg);
}

.legal-links a {
  color: var(--color-text-secondary);
  text-decoration: none;
  font-size: var(--font-size-sm);
  transition: color 0.3s var(--transition-smooth);
}

.legal-links a:hover {
  color: var(--color-accent);
}

@media (max-width: 1024px) {
  .footer-content {
    grid-template-columns: 1fr 1fr;
    gap: var(--space-xl);
  }
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: var(--space-lg);
  }
  
  .company-info {
    max-width: 100%;
  }
  
  .footer-bottom-content {
    flex-direction: column;
    text-align: center;
  }
  
  .legal-links {
    justify-content: center;
  }
}
</style> 