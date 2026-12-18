<template>
  <div class="products-wrapper">
    <!-- Top Bar: Search & Video Button -->
    <div class="d-flex flex-column flex-sm-row align-items-stretch align-items-sm-center justify-content-between gap-3 mb-4">
      <div class="search-box">
        <div class="input-group">
          <span class="input-group-text search-addon border-end-0">
            <font-awesome-icon :icon="['fas', 'magnifying-glass']" />
          </span>
          <input
            type="text"
            class="form-control search-input border-start-0"
            placeholder="Search products..."
            id="search-value"
            :value="searchValue"
            v-debounce:500ms="searchData"
          />
        </div>
      </div>

      <button
        type="button"
        class="btn btn-sm btn-video d-inline-flex align-items-center justify-content-center gap-2 px-3 py-2 rounded-2 fw-semibold text-nowrap"
        @click="goToProductVideo"
      >
        <font-awesome-icon :icon="['fas', 'video']" />
        <span>Manage Videos</span>
      </button>
    </div>

    <!-- Loading Skeletons -->
    <div class="row g-3" v-if="isLoading">
      <div class="col-12 col-sm-6 col-lg-4" v-for="n in 3" :key="'skeleton-' + n">
        <div class="product-card rounded-3 overflow-hidden h-100" aria-hidden="true">
          <div class="placeholder-glow">
            <div class="placeholder w-100 bg-secondary" style="height: 190px; opacity: 0.18"></div>
          </div>
          <div class="p-3">
            <h5 class="placeholder-glow mb-2">
              <span class="placeholder col-7 rounded"></span>
            </h5>
            <p class="placeholder-glow mb-3">
              <span class="placeholder col-10 rounded"></span>
              <span class="placeholder col-8 rounded"></span>
            </p>
            <div class="d-flex gap-2 placeholder-glow">
              <span class="placeholder col-6 rounded py-3"></span>
              <span class="placeholder col-6 rounded py-3"></span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Empty State -->
    <div v-else-if="noData || products.length === 0" class="state-panel text-center py-5 px-3 rounded-3">
      <div class="state-icon mx-auto mb-3">
        <font-awesome-icon :icon="['fas', 'box-open']" />
      </div>
      <h6 class="text-light fw-semibold mb-1">{{ noData ? 'No Data' : 'No Products Found' }}</h6>
      <p class="text-secondary small mb-0">
        {{ noData ? 'There are no products available yet.' : 'Try adjusting your search query.' }}
      </p>
    </div>

    <!-- Product Cards Grid -->
    <div class="row g-3" v-else>
      <div
        class="col-12 col-sm-6 col-lg-4"
        v-for="item in products"
        :key="item.uid || item.name"
      >
        <div class="product-card rounded-3 overflow-hidden h-100 d-flex flex-column">
          <div class="poster-wrapper position-relative">
            <img
              v-if="item.image && !failedImages[item.uid || item.image]"
              :src="`${baseUrl}/static/images/products/${item.image}`"
              class="poster-img w-100 h-100"
              :alt="item.name || 'Product image'"
              @error="onImageError(item)"
            />
            <div v-else class="poster-fallback w-100 h-100 d-flex align-items-center justify-content-center">
              <font-awesome-icon :icon="['fas', 'box-open']" class="fa-2x opacity-50" />
            </div>
          </div>

          <div class="p-3 d-flex flex-column flex-grow-1">
            <h6 class="product-title text-light fw-semibold mb-2" :title="item.name">
              {{ item.name }}
            </h6>
            <div
              class="product-desc small clamp-4 mb-3"
              v-html="legacyToHtml(item.description)"
            ></div>

            <div class="d-flex gap-2 mt-auto pt-2 border-top border-secondary border-opacity-25">
              <button
                type="button"
                class="btn btn-sm btn-action-edit flex-fill d-inline-flex align-items-center justify-content-center gap-2"
                @click="goToForm(item.uid)"
              >
                <font-awesome-icon :icon="['fas', 'pencil']" />
                <span>Update</span>
              </button>
              <button
                type="button"
                class="btn btn-sm btn-action-delete flex-fill d-inline-flex align-items-center justify-content-center gap-2"
                @click="apiDelete(item.uid)"
              >
                <font-awesome-icon :icon="['fas', 'trash']" />
                <span>Delete</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { legacyToHtml } from '@/utils/html.utils'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'

export default {
  name: 'ProductsComponents',
  components: { FontAwesomeIcon },
  props: {
    products: {
      type: Array,
      default: () => [],
    },
    isLoading: {
      type: Boolean,
      default: false,
    },
    noData: {
      type: Boolean,
      default: false,
    },
  },
  emits: ['searchData', 'goTo', 'apiDelete'],
  data() {
    return {
      searchValue: '',
      baseUrl: baseUrl,
      failedImages: {},
    }
  },
  methods: {
    searchData(value) {
      const inputVal = document.getElementById('search-value')?.value ?? value
      this.searchValue = inputVal
      this.$emit('searchData', inputVal)
    },
    goToForm(item) {
      this.$emit('goTo', item)
    },
    goToProductVideo() {
      this.$router.push({ name: 'video', params: { path: 'products' } })
    },
    legacyToHtml,
    apiDelete(uid) {
      this.$emit('apiDelete', uid)
    },
    onImageError(item) {
      const key = item.uid || item.image
      if (key) {
        this.failedImages = { ...this.failedImages, [key]: true }
      }
    },
  },
}
</script>

<style scoped>
.search-box {
  min-width: 240px;
  max-width: 380px;
  width: 100%;
}

.search-addon {
  background-color: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.12);
  color: rgba(255, 255, 255, 0.55);
}

.search-input {
  background-color: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.search-input::placeholder {
  color: rgba(255, 255, 255, 0.45);
}

.search-input:focus {
  background-color: rgba(255, 255, 255, 0.09);
  border-color: #0d6efd;
  color: #fff;
  box-shadow: none;
}

.btn-video {
  color: #111827;
  background-color: #f59e0b;
  border: 1px solid #f59e0b;
  transition: all 0.15s ease;
}

.btn-video:hover {
  background-color: #fbbf24;
  border-color: #fbbf24;
  color: #111827;
}

.product-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.product-card:hover {
  transform: translateY(-3px);
  border-color: rgba(255, 255, 255, 0.22);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.35);
}

.poster-wrapper {
  height: 190px;
  background-color: rgba(0, 0, 0, 0.3);
  overflow: hidden;
}

.poster-img {
  object-fit: cover;
  transition: transform 0.3s ease;
}

.product-card:hover .poster-img {
  transform: scale(1.03);
}

.poster-fallback {
  color: rgba(255, 255, 255, 0.35);
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0.01));
}

.product-title {
  display: -webkit-box;
  line-clamp: 1;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-desc {
  color: rgba(255, 255, 255, 0.65);
  line-height: 1.45;
  min-height: 4.35em;
}

.clamp-4 {
  display: -webkit-box;
  line-clamp: 3;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.btn-action-edit {
  color: #fbbf24;
  background-color: rgba(251, 191, 36, 0.1);
  border: 1px solid rgba(251, 191, 36, 0.25);
  transition: all 0.15s ease;
}

.btn-action-edit:hover {
  background-color: rgba(251, 191, 36, 0.2);
  border-color: rgba(251, 191, 36, 0.45);
  color: #fde68a;
}

.btn-action-delete {
  color: #f87171;
  background-color: rgba(248, 113, 113, 0.1);
  border: 1px solid rgba(248, 113, 113, 0.25);
  transition: all 0.15s ease;
}

.btn-action-delete:hover {
  background-color: rgba(248, 113, 113, 0.2);
  border-color: rgba(248, 113, 113, 0.45);
  color: #fecaca;
}

.state-panel {
  background-color: rgba(255, 255, 255, 0.03);
  border: 1px dashed rgba(255, 255, 255, 0.14);
}

.state-icon {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgba(255, 255, 255, 0.07);
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.25rem;
}
</style>
