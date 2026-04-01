<template>
  <section id="products" class="py-5 bg-light">
    <div class="container">
      <h2 class="section-title">Our Products</h2>
      <div class="row g-4">
        <div class="col-md-3 col-sm-6" v-for="product in products" :key="product.name">
          <div class="product-card" data-aos="fade-up">
            <img :src="product.image" :alt="product.name">
            <h5>{{ product.name }}</h5>
            <p class="small text-muted">{{ product.description }}</p>
          </div>
        </div>
      </div>
      
      <div class="row mt-5">
        <div class="col-12">
          <div class="alert alert-info">
            <strong>Product Range:</strong> Transformers, Panels, Cables, Switchgears, Circuit Breakers, 
            Motors, Pumps, Lighting Fixtures, and all electrical accessories.
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  {
    name: 'Transformers',
    description: 'Power transformers up to 25MVA',
    image: '/images/products/transformer.jpg'
  },
  {
    name: 'Electrical Panels',
    description: 'Distribution boards, control panels',
    image: '/images/products/panel.jpg'
  },
  {
    name: 'Cables & Wires',
    description: 'All types of electrical cables',
    image: '/images/products/cables.jpg'
  },
  {
    name: 'AC Units',
    description: 'VRF, Split units, Cassette type',
    image: '/images/products/ac-unit.jpg'
  }
]
</script>