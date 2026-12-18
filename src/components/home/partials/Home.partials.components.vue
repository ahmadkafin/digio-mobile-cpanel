<template>
  <div
    class="tab-pane fade show active"
    id="v-pills-home"
    role="tabpanel"
    aria-labelledby="v-pills-home-tab"
    tabindex="0"
  >
    <div class="mb-4">
      <h4 class="text-light fw-bold mb-1">Control Panel</h4>
      <p class="text-secondary small mb-0">Select a configuration module to manage.</p>
    </div>

    <div class="row g-3">
      <div
        class="col-12 col-sm-6 col-xl-4"
        v-for="item in dataCard"
        :key="item.path"
      >
        <div
          class="module-card rounded-3 overflow-hidden h-100 d-flex flex-column"
          role="button"
          tabindex="0"
          @click="goToPage(item.path)"
          @keydown.enter.prevent="goToPage(item.path)"
        >
          <div class="module-thumb position-relative">
            <img
              :src="'/digiomobilecpanel/assets/images/' + item.images + '.jpeg'"
              class="module-img w-100 h-100"
              :alt="item.name"
            />
            <div class="module-thumb-overlay position-absolute inset-0"></div>
            <span
              class="module-accent position-absolute bottom-0 start-0 end-0"
              :style="{ backgroundColor: item.color }"
            ></span>
          </div>

          <div class="p-3 d-flex flex-column flex-grow-1">
            <div class="d-flex align-items-center gap-2 mb-2">
              <span
                class="color-dot flex-shrink-0"
                :style="{ backgroundColor: item.color }"
              ></span>
              <h6 class="text-light fw-semibold mb-0">{{ item.name }}</h6>
            </div>
            <p class="module-desc small mb-3">
              {{ item.description }}
            </p>
            <button
              type="button"
              class="btn btn-sm btn-open mt-auto d-inline-flex align-items-center justify-content-between px-3 py-2 rounded-2 fw-semibold"
              @click.stop="goToPage(item.path)"
            >
              <span>Open Module</span>
              <font-awesome-icon :icon="['fas', 'chevron-right']" />
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'

export default {
  name: 'HomePartialsComponents',
  components: { FontAwesomeIcon },
  data() {
    return {
      dataCard: [],
    }
  },
  mounted() {
    this.buildDataCard()
  },
  methods: {
    buildDataCard() {
      this.dataCard = [
        {
          name: 'Products',
          description: 'Use this if you want to make change on page products',
          color: '#E79800',
          images: 'products',
          path: 'products',
        },
        {
          name: 'Standalone Menu',
          description: 'Use this if you want to make change on page Standalone Menu',
          color: '#C44536',
          images: 'standalone',
          path: 'standalone',
        },
        {
          name: 'Override DIGIO Menu',
          description: 'Use this if you want to make override on DIGIO Menu',
          color: '#4E598C',
          images: 'override_menu',
          path: 'overridedigio',
        },
        {
          name: 'Infrabooks',
          description: 'Use this if you want to make change on page Infrabooks',
          color: '#2E5077',
          images: 'infrabooks',
          path: 'infrabooks',
        },
        {
          name: 'Field Map',
          description: 'Use this if you want to make change on page FieldMap',
          color: '#6A994E',
          images: 'field_map',
          path: 'fieldmap',
        },
      ]
    },
    goToPage(item) {
      this.$router.push({ name: 'config', params: { path: item } })
    },
  },
}
</script>

<style scoped>
.module-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.module-card:hover {
  transform: translateY(-3px);
  border-color: rgba(255, 255, 255, 0.22);
  box-shadow: 0 12px 26px rgba(0, 0, 0, 0.35);
}

.module-thumb {
  height: 140px;
  background-color: rgba(0, 0, 0, 0.3);
  overflow: hidden;
}

.module-img {
  object-fit: cover;
  transition: transform 0.3s ease;
}

.module-card:hover .module-img {
  transform: scale(1.04);
}

.module-thumb-overlay {
  inset: 0;
  background: linear-gradient(to top, rgba(17, 24, 39, 0.65), transparent 60%);
}

.module-accent {
  height: 3px;
}

.color-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
}

.module-desc {
  color: rgba(255, 255, 255, 0.62);
  line-height: 1.45;
}

.btn-open {
  background-color: rgba(255, 255, 255, 0.07);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #e2e8f0;
  transition: all 0.15s ease;
}

.module-card:hover .btn-open,
.btn-open:hover {
  background-color: #0d6efd;
  border-color: #0d6efd;
  color: #fff;
}
</style>
