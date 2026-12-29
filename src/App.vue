<script setup>
import { computed, ref } from 'vue'
import {
  ArrowDown,
  ArrowRight,
  Check,
  Clock3,
  Heart,
  MapPin,
  Menu,
  MessageCircle,
  PackageCheck,
  Search,
  ShieldCheck,
  ShoppingBag,
  Tag,
  Truck,
  X,
} from 'lucide-vue-next'

const phone = '573225192195'
const searchQuery = ref('')
const activeCategory = ref('Todos')
const menuOpen = ref(false)

const categories = ['Todos', 'Cuidado personal', 'Bienestar', 'Bebés']
const products = [
  {
    name: 'Cuidado para tu piel',
    category: 'Cuidado personal',
    description: 'Encuentra tus esenciales de cuidado diario.',
    image:
      'https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?auto=format&fit=crop&w=800&q=85',
    imageAlt: 'Productos para el cuidado de la piel',
    color: 'peach',
    icon: Heart,
  },
  {
    name: 'Bienestar en casa',
    category: 'Bienestar',
    description: 'Opciones para acompañar tu bienestar.',
    image:
      'https://images.unsplash.com/photo-1584308666744-24d5c474f2ae?auto=format&fit=crop&w=800&q=85',
    imageAlt: 'Frasco de vitaminas y productos de bienestar',
    color: 'mint',
    icon: ShieldCheck,
  },
  {
    name: 'Para los más pequeños',
    category: 'Bebés',
    description: 'Lo que necesitas para cuidar a tu bebé.',
    image:
      'https://images.unsplash.com/photo-1515488042361-ee00e0ddd4e4?auto=format&fit=crop&w=800&q=85',
    imageAlt: 'Productos para el cuidado de bebés',
    color: 'lavender',
    icon: Heart,
  },
  {
    name: 'Tu botiquín esencial',
    category: 'Bienestar',
    description: 'Pregúntanos por productos para tu hogar.',
    image:
      'https://images.unsplash.com/photo-1603398938378-e54eab446dde?auto=format&fit=crop&w=800&q=85',
    imageAlt: 'Artículos de cuidado y bienestar',
    color: 'yellow',
    icon: PackageCheck,
  },
]

const filteredProducts = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase('es')
  return products.filter((product) => {
    const matchesCategory =
      activeCategory.value === 'Todos' || product.category === activeCategory.value
    const matchesSearch =
      !query ||
      `${product.name} ${product.category} ${product.description}`
        .toLocaleLowerCase('es')
        .includes(query)
    return matchesCategory && matchesSearch
  })
})

function whatsappLink(message = 'Hola, Droguería Tierra de Oro. Quisiera consultar por un producto.') {
  return `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
}

function orderProduct(product) {
  return whatsappLink(`Hola, quisiera consultar disponibilidad de: ${product.name}.`)
}

function closeMenu() {
  menuOpen.value = false
}
</script>

<template>
  <div class="page-shell">
    <div class="topline">
      <span class="topline-dot"></span>
      <span>Tu bienestar, más cerca de casa</span>
      <span class="topline-divider">·</span>
      <a :href="whatsappLink('Hola, quisiera hacer una consulta.')" target="_blank" rel="noreferrer">
        Escríbenos por WhatsApp <ArrowRight :size="14" />
      </a>
    </div>

    <header class="site-header">
      <a class="brand" href="#inicio" aria-label="Droguería Tierra de Oro, inicio" @click="closeMenu">
        <span class="brand-mark"><span></span><span></span></span>
        <span class="brand-copy">
          <strong>DROGUERÍA</strong>
          <span>TIERRA DE ORO</span>
        </span>
      </a>

      <button
        class="mobile-menu-button"
        type="button"
        :aria-expanded="menuOpen"
        aria-label="Abrir menú"
        @click="menuOpen = !menuOpen"
      >
        <X v-if="menuOpen" :size="22" />
        <Menu v-else :size="22" />
      </button>

      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Navegación principal">
        <a href="#productos" @click="closeMenu">Productos</a>
        <a href="#nosotros" @click="closeMenu">Sobre nosotros</a>
        <a href="#visitanos" @click="closeMenu">Encuéntranos</a>
        <a
          class="nav-cta"
          :href="whatsappLink()"
          target="_blank"
          rel="noreferrer"
          @click="closeMenu"
        >
          <MessageCircle :size="17" /> Haz tu pedido
        </a>
      </nav>
    </header>

    <main>
      <section id="inicio" class="hero section-wrap">
        <div class="hero-copy">
          <div class="eyebrow"><span class="eyebrow-line"></span> CUIDAMOS DE TI Y DE LOS TUYOS</div>
          <h1>Tu bienestar<br />es <span>nuestro norte.</span></h1>
          <p>
            En Droguería Tierra de Oro te atendemos con cariño y estamos cerca cuando más nos
            necesitas.
          </p>
          <div class="hero-actions">
            <a class="button button-primary" href="#productos">
              Explora nuestros productos <ArrowRight :size="18" />
            </a>
            <a class="button button-quiet" href="#nosotros">
              Conócenos <ArrowDown :size="16" />
            </a>
          </div>
          <div class="hero-trust">
            <span class="trust-icon"><Heart :size="17" fill="currentColor" /></span>
            <span><strong>Atención cercana</strong><br />como te mereces</span>
            <span class="trust-separator"></span>
            <span class="trust-icon trust-icon-sun"><Check :size="17" /></span>
            <span><strong>Estamos en tu barrio</strong><br />Alfonso López</span>
          </div>
        </div>

        <div class="hero-art" aria-label="Productos para el cuidado y bienestar">
          <div class="hero-image-frame">
            <img
              src="https://images.unsplash.com/photo-1607619056574-7b8d3ee536b2?auto=format&fit=crop&w=1100&q=90"
              alt="Selección de productos para el cuidado personal"
            />
          </div>
          <div class="hero-sticker">
            <span class="sticker-flower">✳</span>
            <span>Bienestar<br />que se siente</span>
          </div>
          <div class="hero-note">
            <span class="note-icon"><Heart :size="19" /></span>
            <span>Un lugar<br />para cuidarte</span>
          </div>
          <span class="hero-sparkle sparkle-one">✳</span>
          <span class="hero-sparkle sparkle-two">✳</span>
          <span class="hero-dot-pattern"></span>
        </div>
        <span class="hero-sunburst" aria-hidden="true">✳</span>
      </section>

      <section class="promise-strip" aria-label="Nuestros compromisos">
        <div><Heart :size="19" /><span>Atención con cariño</span></div>
        <span class="promise-divider"></span>
        <div><ShieldCheck :size="19" /><span>Productos para tu bienestar</span></div>
        <span class="promise-divider"></span>
        <div><MessageCircle :size="19" /><span>Pedidos fáciles por WhatsApp</span></div>
      </section>

      <section id="productos" class="products-section section-wrap">
        <div class="section-heading">
          <div>
            <div class="eyebrow"><span class="eyebrow-line"></span> UN POQUITO DE TODO, PARA TI</div>
            <h2>Lo que necesitas,<br /><span>cerquita de ti.</span></h2>
          </div>
          <p>
            Mira algunas de nuestras categorías. ¿Buscas algo específico? Escríbenos y con gusto te
            contamos si está disponible.
          </p>
        </div>

        <div class="catalog-tools">
          <div class="category-list" aria-label="Filtrar por categoría">
            <button
              v-for="category in categories"
              :key="category"
              type="button"
              :class="{ active: activeCategory === category }"
              @click="activeCategory = category"
            >
              {{ category }}
            </button>
          </div>
          <label class="search-box">
            <Search :size="17" />
            <input v-model="searchQuery" type="search" placeholder="¿Qué estás buscando?" />
          </label>
        </div>

        <div v-if="filteredProducts.length" class="product-grid">
          <article v-for="(product, index) in filteredProducts" :key="product.name" class="product-card">
            <div class="product-image" :class="`image-${product.color}`">
              <img :src="product.image" :alt="product.imageAlt" loading="lazy" />
              <span class="product-number">0{{ index + 1 }}</span>
              <span class="product-icon"><component :is="product.icon" :size="18" /></span>
            </div>
            <div class="product-info">
              <span class="product-category">{{ product.category }}</span>
              <h3>{{ product.name }}</h3>
              <p>{{ product.description }}</p>
              <a :href="orderProduct(product)" target="_blank" rel="noreferrer">
                Consultar por WhatsApp <ArrowRight :size="16" />
              </a>
            </div>
          </article>
        </div>
        <div v-else class="empty-state">
          <Search :size="24" />
          <p>No encontramos esa categoría. <a :href="whatsappLink()">Pregúntanos por WhatsApp.</a></p>
        </div>

        <div class="catalog-footnote">
          <span class="footnote-mark">i</span>
          <p>Las imágenes son ilustrativas. Consulta disponibilidad y precio directamente con nosotros.</p>
          <a :href="whatsappLink()" target="_blank" rel="noreferrer">
            Preguntar ahora <ArrowRight :size="15" />
          </a>
        </div>
      </section>

      <section id="nosotros" class="about-section">
        <div class="about-inner section-wrap">
          <div class="about-photo">
            <img
              src="https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1000&q=85"
              alt="Profesional de la salud brindando atención"
              loading="lazy"
            />
            <div class="about-photo-caption">
              <span class="caption-heart"><Heart :size="18" fill="currentColor" /></span>
              <span>Una atención más<br /><strong>humana y cercana</strong></span>
            </div>
            <span class="about-photo-dots"></span>
          </div>
          <div class="about-copy">
            <div class="eyebrow"><span class="eyebrow-line"></span> SOMOS PARTE DE TU COMUNIDAD</div>
            <h2>Un poquito de<br />cuidado hace <span>mucho.</span></h2>
            <p>
              Somos Droguería Tierra de Oro, tu droguería de confianza en el barrio Alfonso López.
              Queremos que encuentres lo que necesitas con una atención amable, sencilla y siempre
              pensando en tu bienestar.
            </p>
            <ul class="about-list">
              <li><span><Check :size="15" /></span> Te atendemos con calidez y respeto</li>
              <li><span><Check :size="15" /></span> Estamos cerca de ti, en tu barrio</li>
              <li><span><Check :size="15" /></span> Puedes consultarnos fácil por WhatsApp</li>
            </ul>
            <a class="button button-primary about-button" :href="whatsappLink()" target="_blank" rel="noreferrer">
              <MessageCircle :size="17" /> Hablemos por WhatsApp
            </a>
          </div>
        </div>
      </section>

      <section class="info-section section-wrap">
        <div class="info-heading">
          <div class="eyebrow"><span class="eyebrow-line"></span> INFORMACIÓN DE EJEMPLO</div>
          <h2>Más facilidades<br /><span>para ti y tu familia.</span></h2>
          <p>Estos datos quedan como guía y se pueden actualizar cuando tengas la información real.</p>
        </div>
        <div class="info-grid">
          <article class="info-card">
            <div class="info-card-top">
              <span class="info-icon"><Heart :size="19" /></span>
              <span class="info-status">Texto por completar</span>
            </div>
            <h3>Nuestra historia</h3>
            <p>
              Aquí podrás contar desde cuándo haces parte del barrio y cómo es la atención que
              quieres brindar.
            </p>
            <span class="info-card-note">Espacio de ejemplo para personalizar</span>
          </article>

          <article class="info-card">
            <div class="info-card-top">
              <span class="info-icon info-icon-gold"><Tag :size="19" /></span>
              <span class="info-status">Sin ofertas confirmadas</span>
            </div>
            <h3>Promociones</h3>
            <p>
              Cuando tengas una oferta, podrás poner aquí el producto, su vigencia y las
              condiciones.
            </p>
            <a
              class="info-card-link"
              :href="whatsappLink('Hola, ¿tienen promociones vigentes?')"
              target="_blank"
              rel="noreferrer"
            >
              Consultar promociones <ArrowRight :size="15" />
            </a>
          </article>

          <article class="info-card">
            <div class="info-card-top">
              <span class="info-icon info-icon-peach"><Truck :size="19" /></span>
              <span class="info-status">Cobertura por confirmar</span>
            </div>
            <h3>Domicilios</h3>
            <p>
              Pregunta si llegamos a tu barrio, cuál es el costo y cuánto tarda el domicilio.
            </p>
            <a
              class="info-card-link"
              :href="whatsappLink('Hola, quisiera consultar cobertura, costo y tiempo de domicilio.')"
              target="_blank"
              rel="noreferrer"
            >
              Consultar domicilio <ArrowRight :size="15" />
            </a>
          </article>

          <article class="info-card">
            <div class="info-card-top">
              <span class="info-icon info-icon-lilac"><Clock3 :size="19" /></span>
              <span class="info-status">Horario por confirmar</span>
            </div>
            <h3>Horario de atención</h3>
            <p>
              Aún no publicamos un horario. Escríbenos antes de visitarnos para confirmar si estamos
              atendiendo.
            </p>
            <a
              class="info-card-link"
              :href="whatsappLink('Hola, ¿me podrían confirmar el horario de atención de hoy?')"
              target="_blank"
              rel="noreferrer"
            >
              Confirmar horario <ArrowRight :size="15" />
            </a>
          </article>
        </div>
      </section>

      <section id="visitanos" class="visit-section section-wrap">
        <div class="visit-heading">
          <div class="eyebrow"><span class="eyebrow-line"></span> NOS ENCANTARÁ VERTE</div>
          <h2>Estamos <span>cerquita.</span></h2>
          <p>Pasa a saludarnos en Santander de Quilichao o escríbenos por WhatsApp.</p>
        </div>
        <div class="visit-card">
          <div class="visit-details">
            <div class="visit-detail">
              <span class="detail-icon"><MapPin :size="20" /></span>
              <div>
                <span class="detail-label">ENCUÉNTRANOS EN</span>
                <strong>Carrera 11, Calle 1-87</strong>
                <span>Barrio Alfonso López</span>
                <span>Santander de Quilichao, Cauca</span>
              </div>
            </div>
            <div class="visit-detail">
              <span class="detail-icon detail-icon-chat"><MessageCircle :size="20" /></span>
              <div>
                <span class="detail-label">ESCRÍBENOS AL WHATSAPP</span>
                <strong>322 519 2195</strong>
                <span>Pedidos y consultas</span>
              </div>
            </div>
            <a
              class="button button-primary map-button"
              href="https://www.google.com/maps/search/?api=1&query=Drogueria+Tierra+de+Oro+Carrera+11+Calle+1-87+Alfonso+Lopez+Santander+de+Quilichao+Cauca"
              target="_blank"
              rel="noreferrer"
            >
              <MapPin :size="17" /> Cómo llegar <ArrowRight :size="16" />
            </a>
          </div>
          <a
            class="map-art"
            href="https://www.google.com/maps/search/?api=1&query=Drogueria+Tierra+de+Oro+Carrera+11+Calle+1-87+Alfonso+Lopez+Santander+de+Quilichao+Cauca"
            target="_blank"
            rel="noreferrer"
            aria-label="Abrir ubicación en Google Maps"
          >
            <div class="map-grid"></div>
            <span class="map-road road-one"></span>
            <span class="map-road road-two"></span>
            <span class="map-road road-three"></span>
            <span class="map-road road-four"></span>
            <span class="map-block block-one"></span>
            <span class="map-block block-two"></span>
            <span class="map-block block-three"></span>
            <span class="map-block block-four"></span>
            <span class="map-pin"><MapPin :size="23" fill="currentColor" /></span>
            <span class="map-place">Droguería Tierra de Oro</span>
            <span class="map-open">Abrir en Google Maps <ArrowRight :size="14" /></span>
          </a>
        </div>
      </section>

      <section class="closing-banner section-wrap">
        <div class="closing-sparkle">✳</div>
        <div>
          <span class="closing-kicker">AQUÍ ESTAMOS PARA TI</span>
          <h2>¿Te ayudamos a encontrar algo?</h2>
          <p>Cuéntanos qué necesitas. ¡Será un gusto atenderte!</p>
        </div>
        <a class="button button-light" :href="whatsappLink()" target="_blank" rel="noreferrer">
          <MessageCircle :size="18" /> Escríbenos por WhatsApp <ArrowRight :size="16" />
        </a>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-main section-wrap">
        <a class="brand footer-brand" href="#inicio">
          <span class="brand-mark"><span></span><span></span></span>
          <span class="brand-copy">
            <strong>DROGUERÍA</strong>
            <span>TIERRA DE ORO</span>
          </span>
        </a>
        <p>Un lugar cercano para cuidar de ti y de los que más quieres.</p>
        <a class="footer-whatsapp" :href="whatsappLink()" target="_blank" rel="noreferrer">
          <MessageCircle :size="17" /> 322 519 2195
        </a>
      </div>
      <div class="footer-bottom section-wrap">
        <span>© {{ new Date().getFullYear() }} Droguería Tierra de Oro</span>
        <span>Hecho con <Heart :size="13" fill="currentColor" /> en Alfonso López</span>
      </div>
    </footer>

    <a class="floating-whatsapp" :href="whatsappLink()" target="_blank" rel="noreferrer" aria-label="Pedir por WhatsApp">
      <MessageCircle :size="23" />
      <span>¿Hacemos tu pedido?</span>
      <ShoppingBag :size="17" />
    </a>
  </div>
</template>
