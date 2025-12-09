<template>
  <q-layout view="hHh lpR fFf">
    <q-page-container>
      <div class="flex flex-center" style="min-height: 100vh; background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);">
        <q-card class="notfound-card">
          <q-card-section class="text-center q-pa-xl">
            <div class="text-h1 text-weight-bold text-grey-4 q-mb-md" style="font-size: 8rem; line-height: 1;">
              404
            </div>
            <div class="text-h3 text-weight-bold q-mb-md">Página No Encontrada</div>
            <div class="text-h6 text-grey-7 q-mb-lg">
              Lo sentimos, la página que buscas no existe
            </div>
            <div class="text-body1 text-grey-6 q-mb-xl">
              Es posible que la URL esté mal escrita o que la página haya sido movida.
            </div>
            <div class="row justify-center q-gutter-md">
              <q-btn
                label="Volver al Inicio"
                color="primary"
                size="lg"
                unelevated
                @click="goHome"
                icon="home"
              />
              <q-btn
                label="Ir Atrás"
                color="grey-7"
                size="lg"
                unelevated
                @click="goBack"
                icon="arrow_back"
              />
            </div>
          </q-card-section>
        </q-card>
      </div>
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goHome = () => {
  const userRole = localStorage.getItem('userRole')
  
  if (userRole === 'ADMINISTRADOR' || userRole === 'administrador') {
    router.push('/app/inicio')
  } else if (userRole === 'INSTRUCTOR' || userRole === 'instructor') {
    router.push('/app/instructor/bitacoras')
  } else if (userRole === 'APRENDIZ' || userRole === 'aprendiz' || userRole === 'apprentice') {
    router.push('/app/aprendiz/inicio')
  } else {
    router.push('/')
  }
}

const goBack = () => {
  router.go(-1)
}
</script>

<style scoped>
.notfound-card {
  max-width: 700px;
  width: 90%;
  border-radius: 24px;
  box-shadow: 0 10px 40px rgba(58, 226, 7, 0.2);
}
</style>
