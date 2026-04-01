<template>
  <nav class="navbar navbar-expand-lg fixed-top">
    <div class="container">
      <router-link class="navbar-brand" to="/">
        <img src="/images/logo.jpeg" alt="ASAM Electrical" />
      </router-link>

      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNav"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <router-link class="nav-link" to="/">{{ $t('nav.home') }}</router-link>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#services">{{ $t('nav.services') }}</a>
          </li>
          <li class="nav-item">
            <router-link class="nav-link" to="/projects">{{ $t('nav.projects') }}</router-link>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#products">{{ $t('nav.products') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#contact">{{ $t('nav.contact') }}</a>
          </li>
        </ul>

        <!-- Language Switcher -->
        <LanguageSwitcher />
      </div>
    </div>
  </nav>
</template>

<script setup>
import LanguageSwitcher from './LanguageSwitcher.vue'
</script>
