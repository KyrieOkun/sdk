<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <div id="app">
    <RouterView />
  </div>
</template>

<style>
:root {
  --color-primary-bg: #0A0A0A;
  --color-secondary-bg: #1A1A1A;
  --color-card-bg: rgba(26, 26, 26, 0.8);
  --color-text-primary: #F5F5F5;
  --color-text-secondary: #B0B0B0;
  --color-accent: #00A4FF;
  --color-accent-hover: #0088CC;
  --color-glass-bg: rgba(255, 255, 255, 0.1);
  --color-border: rgba(255, 255, 255, 0.1);
  --color-border-accent: rgba(0, 164, 255, 0.3);
  
  --space-xs: 8px;
  --space-sm: 16px;
  --space-md: 24px;
  --space-lg: 32px;
  --space-xl: 48px;
  --space-xxl: 64px;
  --space-section: 96px;
  --space-section-lg: 128px;
  
  --font-family-body: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-family-mono: 'JetBrains Mono', 'Fira Code', Monaco, Consolas, monospace;
  --font-size-xs: 12px;
  --font-size-sm: 14px;
  --font-size-base: 16px;
  --font-size-lg: 18px;
  --font-size-xl: 24px;
  --font-size-2xl: 32px;
  --font-size-3xl: 48px;
  --font-size-4xl: 64px;
  
  --border-radius-sm: 8px;
  --border-radius-md: 16px;
  --border-radius-lg: 24px;
  
  --z-index-dropdown: 1000;
  --z-index-sticky: 1020;
  --z-index-modal: 1050;
  
  --transition-smooth: cubic-bezier(0.25, 0.1, 0.25, 1);
  --transition-duration: 0.6s;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: var(--font-family-body);
  background: var(--color-primary-bg);
  color: var(--color-text-primary);
  line-height: 1.6;
  overflow-x: hidden;
}

body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(ellipse at 20% 20%, rgba(0, 164, 255, 0.15) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 80%, rgba(138, 43, 226, 0.1) 0%, transparent 50%),
    radial-gradient(ellipse at 40% 70%, rgba(0, 255, 255, 0.08) 0%, transparent 50%);
  z-index: -1;
  pointer-events: none;
}

#app {
  min-height: 100vh;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 var(--space-md);
}

@media (max-width: 768px) {
  .container {
    padding: 0 var(--space-sm);
  }
}

.glass-card {
  background: var(--color-glass-bg);
  backdrop-filter: blur(16px);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-md);
  padding: var(--space-lg);
  transition: all var(--transition-duration) var(--transition-smooth);
}

.glass-card:hover {
  border-color: var(--color-border-accent);
  transform: translateY(-2px);
  box-shadow: 0 0 40px rgba(0, 164, 255, 0.1);
}

.btn-primary {
  background: linear-gradient(135deg, var(--color-accent), #0088CC);
  color: white;
  border: none;
  border-radius: var(--border-radius-sm);
  padding: var(--space-sm) var(--space-lg);
  font-family: var(--font-family-body);
  font-size: var(--font-size-base);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s var(--transition-smooth);
  text-decoration: none;
  display: inline-block;
  text-align: center;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 164, 255, 0.3);
  background: linear-gradient(135deg, var(--color-accent-hover), #006699);
}

.btn-secondary {
  background: transparent;
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-sm);
  padding: var(--space-sm) var(--space-lg);
  font-family: var(--font-family-body);
  font-size: var(--font-size-base);
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s var(--transition-smooth);
  text-decoration: none;
  display: inline-block;
  text-align: center;
  backdrop-filter: blur(8px);
}

.btn-secondary:hover {
  border-color: var(--color-border-accent);
  background: var(--color-glass-bg);
  transform: translateY(-2px);
}

.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: all var(--transition-duration) var(--transition-smooth);
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

.text-gradient {
  background: linear-gradient(135deg, var(--color-text-primary), var(--color-accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.section {
  padding: var(--space-section) 0;
}

.section-lg {
  padding: var(--space-section-lg) 0;
}

@media (max-width: 768px) {
  .section {
    padding: var(--space-xxl) 0;
  }
  
  .section-lg {
    padding: var(--space-section) 0;
  }
}
</style>
