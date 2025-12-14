<template>
  <section id="about" class="about">
    <div class="container">
      <div class="about-content">
        <h2>SOBRE MIM</h2>
        <p class="subtitle">Conheça meu perfil</p>

        <p class="text">
          Sou um cientista de dados dedicado com sólida formação em estatística,
          programação e aprendizagem de máquina. Ao longo da minha carreira, desenvolvi
          expertise em análise exploratória de dados, construção de modelos preditivos,
          processamento de linguagem natural e desenvolvimento de soluções de IA. Minha
          paixão é transformar dados brutos em insights acionáveis que impulsionam
          decisões estratégicas e criam valor tangível para os negócios.
        </p>

        <p class="text">
          Trabalho com tecnologias modernas como Python, SQL, TensorFlow, scikit-learn e
          ferramentas de visualização avançadas. Sou colaborativo, comunicativo e sempre
          buscando aprender novas técnicas e tendências em data science e IA. Entre em
          contato e vamos começar a desbloquear o poder dos seus dados hoje mesmo!
        </p>

        <button class="download-btn">
          ⬇️ Download Resumo
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.about {
  padding: 5rem 0;
  background-color: rgba(26, 31, 58, 0.3);
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

.about-content {
  max-width: 48rem;
  margin: 0 auto;
  text-align: center;
}

.about-content h2 {
  margin-bottom: 1rem;
  color: var(--foreground);
}

.subtitle {
  font-size: 0.875rem;
  color: var(--accent);
  font-weight: 600;
  margin-bottom: 2rem;
}

.text {
  font-size: 1rem;
  color: var(--secondary-foreground);
  line-height: 1.8;
  margin-bottom: 2rem;
}

@media (min-width: 768px) {
  .text {
    font-size: 1.125rem;
  }
}

.download-btn {
  background-color: var(--accent);
  color: var(--accent-foreground);
  padding: 1rem 2rem;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 0.5rem;
  transition: all 0.3s ease;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.download-btn:hover {
  background-color: #0099ff;
  transform: scale(1.05);
}

.download-btn:active {
  transform: scale(0.98);
}
</style>
