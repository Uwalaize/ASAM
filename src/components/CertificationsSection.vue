<template>
  <section class="py-5">
    <div class="container">
      <h2 class="section-title">Certifications</h2>
      <div class="row">
        <div class="col-md-3 col-sm-6 mb-4" v-for="cert in certifications" :key="cert.name">
          <div class="text-center">
            <img :src="cert.image" :alt="cert.name" class="img-fluid mb-2" style="height: 80px">
            <h6>{{ cert.name }}</h6>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const certifications = [
  {
    name: 'ZCRB Registration',
    image: '/images/certifications/zcrb.png'
  },
  {
    name: 'TIN Certificate',
    image: '/images/certifications/tin.png'
  },
  {
    name: 'VAT Registration',
    image: '/images/certifications/vat.png'
  },
  {
    name: 'Business License',
    image: '/images/certifications/license.png'
  }
]
</script>