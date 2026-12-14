<template>
 <div id="app">
  <ProductCard name="Українська вишиванка" description= "Стильна вишиванка з орнаментами " price="1500" image="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQjV8q8-09yWDr6RN4hqR2IoMNw5eiCUnu4bbZ7uIoy5A&s=10"/>
 </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue';

export default {
  name: 'App',
  components: {
    ProductCard
  }
}
</script>

