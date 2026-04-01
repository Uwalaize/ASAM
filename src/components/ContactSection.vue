<template>
  <section id="contact" class="py-5 bg-dark text-white">
    <div class="container">
      <h2 class="section-title text-white">Contact Us</h2>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="text-center">
            <i class="fas fa-map-marker-alt fa-3x mb-3"></i>
            <h5>Address</h5>
            <p>Kijangwani, P.O. Box 4695<br>Posta Office - Zanzibar</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="text-center">
            <i class="fas fa-phone fa-3x mb-3"></i>
            <h5>Phone</h5>
            <p>+255 625 400 400<br>+255 777 414 084</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="text-center">
            <i class="fas fa-envelope fa-3x mb-3"></i>
            <h5>Email</h5>
            <p>asamelectricals@gmail.com<br>info@asam.co.tz</p>
          </div>
        </div>
      </div>
      
      <div class="row mt-4">
        <div class="col-12 text-center">
          <h5>Website</h5>
          <a href="https://www.asam.co.tz" class="text-white">www.asam.co.tz</a>
        </div>
      </div>
      
      <div class="row mt-4">
        <div class="col-md-8 mx-auto">
          <form @submit.prevent="submitForm">
            <div class="row g-3">
              <div class="col-md-6">
                <input type="text" class="form-control" v-model="form.name" placeholder="Your Name" required>
              </div>
              <div class="col-md-6">
                <input type="email" class="form-control" v-model="form.email" placeholder="Your Email" required>
              </div>
              <div class="col-12">
                <input type="text" class="form-control" v-model="form.subject" placeholder="Subject">
              </div>
              <div class="col-12">
                <textarea class="form-control" rows="5" v-model="form.message" placeholder="Your Message"></textarea>
              </div>
              <div class="col-12 text-center">
                <button type="submit" class="btn btn-primary-custom">Send Message</button>
              </div>
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const submitForm = () => {
  // For frontend only, you can use mailto or formspree
  window.location.href = `mailto:asamelectricals@gmail.com?subject=${form.subject}&body=Name: ${form.name}%0AEmail: ${form.email}%0A%0A${form.message}`
  alert('Thank you for contacting us. We will get back to you soon!')
  Object.keys(form).forEach(key => form[key] = '')
}
</script>