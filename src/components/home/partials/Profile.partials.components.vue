<template>
  <div
    class="tab-pane fade"
    id="v-pills-profile"
    role="tabpanel"
    aria-labelledby="v-pills-profile-tab"
    tabindex="1"
  >
    <div class="mb-4">
      <h4 class="text-light fw-bold mb-1">App Settings</h4>
      <p class="text-secondary small mb-0">
        Configure global mobile app behavior, versioning, and notices.
      </p>
    </div>

    <div class="row g-3">
      <div class="col-12 col-sm-6 col-xl-4" v-for="item in dataCard" :key="item.path">
        <div class="module-card rounded-3 overflow-hidden h-100 d-flex flex-column">
          <div class="module-thumb position-relative">
            <img
              :src="'/digiomobilecpanel/assets/images/' + item.images + '.png'"
              class="module-img w-100 h-100"
              :alt="item.name"
            />
            <div class="module-thumb-overlay position-absolute"></div>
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

            <!-- Version Input -->
            <div v-if="item.type === 'input'" class="mt-auto d-flex flex-column gap-2">
              <input
                type="text"
                class="form-control form-control-sm dark-input"
                placeholder="e.g. 1.0.0"
                v-model="version"
              />
              <button
                type="button"
                class="btn btn-sm btn-open d-inline-flex align-items-center justify-content-between px-3 py-2 rounded-2 fw-semibold"
                @click="submitToServer(item)"
              >
                <span>Save Version</span>
                <font-awesome-icon :icon="['fas', 'chevron-right']" />
              </button>
            </div>

            <!-- Page Navigation -->
            <button
              v-else-if="item.type === 'page'"
              type="button"
              class="btn btn-sm btn-open mt-auto d-inline-flex align-items-center justify-content-between px-3 py-2 rounded-2 fw-semibold"
              @click="goToPage(item.path)"
            >
              <span>Open Module</span>
              <font-awesome-icon :icon="['fas', 'chevron-right']" />
            </button>

            <!-- Toggle Switch -->
            <div v-else-if="item.type === 'checkbox'" class="mt-auto">
              <input
                type="checkbox"
                class="btn-check"
                :id="item.path"
                :checked="item.model"
                v-model="item.model"
                autocomplete="off"
                @change="changeToServer(item)"
              />
              <label
                class="btn btn-sm w-100 d-inline-flex align-items-center justify-content-between px-3 py-2 rounded-2 fw-semibold"
                :class="item.model ? 'btn-toggle--on' : 'btn-toggle--off'"
                :for="item.path"
              >
                <span v-if="item.path === 'documentSecure'">
                  {{ item.model ? 'Document Locked' : 'Document Unlocked' }}
                </span>
                <span v-else-if="item.path === 'isMaintenance'">
                  {{ item.model ? 'Maintenance Active' : 'Maintenance Off' }}
                </span>
                <span
                  class="status-dot"
                  :class="item.model ? 'status-dot--on' : 'status-dot--off'"
                ></span>
              </label>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import apiServices from '@/services/api.services'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'

export default {
  name: 'ProfilePartialsComponents',
  components: { FontAwesomeIcon },
  data() {
    return {
      dataCard: [],
      version: '0',
      isDocumentSecure: false,
      isMaintenance: false,
    }
  },
  mounted() {
    this.buildDataCard()
    this.getInit()
  },
  methods: {
    getInit() {
      apiServices.initConfig().then((response) => {
        this.version = response.data.currentVersion
        this.isDocumentSecure = response.data.isDocumentSecure
        this.isMaintenance = response.data.isMaintenance
        this.buildDataCard()
      })
    },
    buildDataCard() {
      this.dataCard = [
        {
          name: 'Current Version',
          description: 'Use this to change the app version (applies on cold start).',
          color: '#E79800',
          images: 'SemanticVersioning',
          path: 'version',
          type: 'input',
        },
        {
          name: 'Change Locked Document',
          description:
            'Enable this to control whether the document viewer allows screenshots (applies on cold start).',
          color: '#C44536',
          images: 'no-screenshot',
          path: 'documentSecure',
          type: 'checkbox',
          model: this.isDocumentSecure,
        },
        {
          name: 'Maintenance Apps',
          description:
            'Enable this to notify users when the app is under maintenance (applies on cold start).',
          color: '#2E5077',
          images: 'maintenance',
          path: 'isMaintenance',
          type: 'checkbox',
          model: this.isMaintenance,
        },
        {
          name: 'Notices',
          description: 'Use this to manage app notices, banners, and call-to-action targets.',
          color: '#4E598C',
          images: 'new_icon_new_font',
          path: 'notices',
          type: 'page',
        },
      ]
    },
    goToPage(path) {
      this.$router.push({ name: 'config', params: { path } })
    },
    changeToServer(item) {
      if (item.path === 'documentSecure') {
        this.isDocumentSecure = !this.isDocumentSecure
        this.apiCall({
          isDocumentSecure: this.isDocumentSecure,
        })
      } else if (item.path === 'isMaintenance') {
        this.isMaintenance = !this.isMaintenance
        this.apiCall({
          isAppMaintenance: this.isMaintenance,
        })
      }
    },
    submitToServer(item) {
      if (item.path === 'version') {
        if (this.version === '' || this.version === null) {
          this.$toast.error('Version cannot be empty!')
        } else {
          this.apiCall({
            currentVersion: this.version,
          })
        }
      }
    },
    apiCall(data) {
      apiServices
        .changeConfig(data)
        .then(() => {
          this.$toast.success('201 - berhasil ubah data')
        })
        .catch((e) => {
          const status = e.response?.status || e.response?.data?.status
          const msg = e.response?.data?.message || e.message
          this.$toast.error(`Error : ${status || 500} - ${msg}`)
        })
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

.dark-input {
  background-color: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.14);
  color: #fff;
}

.dark-input:focus {
  background-color: rgba(255, 255, 255, 0.1);
  border-color: #0d6efd;
  color: #fff;
  box-shadow: none;
}

.btn-open {
  background-color: rgba(255, 255, 255, 0.07);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: #e2e8f0;
  transition: all 0.15s ease;
}

.btn-open:hover {
  background-color: #0d6efd;
  border-color: #0d6efd;
  color: #fff;
}

.btn-toggle--on {
  background-color: rgba(245, 158, 11, 0.16);
  border: 1px solid rgba(245, 158, 11, 0.45);
  color: #fde68a;
  transition: all 0.15s ease;
}

.btn-toggle--on:hover {
  background-color: rgba(245, 158, 11, 0.25);
  color: #fef3c7;
}

.btn-toggle--off {
  background-color: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: rgba(255, 255, 255, 0.72);
  transition: all 0.15s ease;
}

.btn-toggle--off:hover {
  background-color: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.status-dot--on {
  background-color: #fbbf24;
  box-shadow: 0 0 8px rgba(251, 191, 36, 0.7);
}

.status-dot--off {
  background-color: rgba(255, 255, 255, 0.35);
}
</style>
