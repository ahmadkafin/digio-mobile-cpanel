<template>
  <div class="container py-4">
    <div class="card p-5 bg-dark">
      <div class="d-flex justify-content-between mb-3">
        <h5 class="d-flex align-items-center gap-2 mb-3 flex-nowrap text-light">
          <span @click="goBack" class="goback-btn d-inline-flex align-items-center">
            <font-awesome-icon :icon="['fas', 'arrow-left-long']" />
          </span>
          <span class="past-page">Home</span>
          <span class="breadcrumbs d-inline-flex align-items-center">
            <font-awesome-icon :icon="['fas', 'chevron-right']" />
          </span>
          <span class="text-truncate past-page">{{ title }}</span>
          <span class="breadcrumbs d-inline-flex align-items-center">
            <font-awesome-icon :icon="['fas', 'chevron-right']" />
          </span>
          <span class="text-truncate">{{ subtitle }}</span>
        </h5>
        <div class="d-grid">
          <button class="btn btn-sm btn-success" @click="goToAdd">
            <font-awesome-icon :icon="['fas', 'plus']" />
          </button>
        </div>
      </div>

      <div class="videos-wrapper">
        <!-- Category Pills & Search Bar -->
        <div
          class="d-flex flex-column flex-md-row align-items-md-center justify-content-between gap-3 mb-4"
        >
          <div class="pills-slot">
            <PillsProductsVue :pCategories="categories" @filterVideoFeed="filterVideoFeed($event)" />
          </div>

          <div class="search-box ms-md-auto">
            <div class="input-group">
              <span class="input-group-text search-addon border-end-0">
                <font-awesome-icon :icon="['fas', 'magnifying-glass']" />
              </span>
              <input
                type="text"
                class="form-control search-input border-start-0"
                placeholder="Search videos..."
                id="search-video-value"
                :value="searchValue"
                v-debounce:500ms="searchData"
              />
            </div>
          </div>
        </div>

        <ListVideoWrapperProducts
          :vData="vData"
          :currentPage="query.page"
          :isLoading="isLoading"
          @changePage="changePage"
          @viewVideo="openPreview($event)"
          @deleteVideo="handleDelete($event)"
          @switchEnable="handleToggleEnable($event)"
        />

        <!-- Video Preview Modal -->
        <div
          v-if="previewVideo"
          class="video-modal-backdrop d-flex align-items-center justify-content-center p-3"
          @click.self="closePreview"
        >
          <div class="video-modal rounded-3 shadow-lg w-100">
            <div
              class="d-flex align-items-center justify-content-between gap-2 p-3 border-bottom border-secondary border-opacity-25"
            >
              <div class="d-flex align-items-center gap-2 overflow-hidden">
                <font-awesome-icon :icon="['fas', 'video']" class="text-primary flex-shrink-0" />
                <h6 class="mb-0 text-light fw-semibold text-truncate">
                  {{ previewVideo.video_name || 'Video Preview' }}
                </h6>
                <span
                  class="badge flex-shrink-0"
                  :class="previewVideo.isEnable ? 'status-badge--active' : 'status-badge--inactive'"
                >
                  {{ previewVideo.isEnable ? 'Enabled' : 'Disabled' }}
                </span>
              </div>
              <button
                type="button"
                class="btn btn-sm btn-outline-secondary border-0 text-light flex-shrink-0"
                @click="closePreview"
              >
                <font-awesome-icon :icon="['fas', 'xmark']" />
              </button>
            </div>

            <div class="p-3">
              <div class="preview-frame rounded-3 overflow-hidden mb-3">
                <video
                  v-if="previewVideo.video_path"
                  :src="`${baseUrl}/${previewVideo.video_path}`"
                  :poster="
                    previewVideo.video_thumbnail_path
                      ? `${baseUrl}/${previewVideo.video_thumbnail_path}`
                      : undefined
                  "
                  controls
                  class="w-100 d-block preview-player"
                ></video>
                <div
                  v-else
                  class="d-flex align-items-center justify-content-center text-secondary py-5 small"
                >
                  No video file available.
                </div>
              </div>

              <p class="small text-secondary mb-0">
                {{ previewVideo.video_description || 'No description provided.' }}
              </p>
            </div>

            <div
              class="d-flex justify-content-end px-3 py-2 border-top border-secondary border-opacity-25"
            >
              <button type="button" class="btn btn-sm btn-secondary" @click="closePreview">
                Close
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import apiServices from '@/services/api.services'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'
import PillsProductsVue from '@/components/products/pills.products.vue'
import ListVideoWrapperProducts from '@/components/products/list_video_wrapper.products.vue'

export default {
  name: 'VideoProductsView',
  components: { PillsProductsVue, ListVideoWrapperProducts },
  data() {
    return {
      path: this.$route.params.path,
      baseUrl,
      isLoading: false,
      categories: [],
      title: '',
      subtitle: '',
      searchValue: '',
      previewVideo: null,
      vData: { docs: [], pages: 0, total: 0 },
      query: {
        page: 1,
        paginate: 10,
        orderBy: 'created_at',
        sortBy: 'DESC',
        productId: '',
      },
    }
  },
  mounted() {
    this.title = 'Config ' + this.path.toUpperCase()
    this.subtitle = 'Video'
    this.fetchCategories()
    this.fetchVideoFeed()
  },
  methods: {
    goBack() {
      this.$router.back()
    },
    goToAdd() {
      this.$router.push({
        name: 'video-add',
      })
    },
    fetchCategories() {
      apiServices
        .getProductsCategories()
        .then((res) => {
          this.categories = Array.isArray(res.data?.data) ? res.data.data : []
        })
        .catch(() => {
          this.categories = []
        })
    },
    fetchVideoFeed() {
      this.isLoading = true
      apiServices
        .fetchVideoFeed(this.query, this.searchValue)
        .then((res) => {
          this.vData = res.data?.data || { docs: [], pages: 0, total: 0 }
        })
        .catch((e) => {
          const status = e.response?.status || e.response?.data?.status || 500
          const msg = e.response?.data?.message || e.response?.data?.resp || e.message
          this.$toast.error(`Error : ${status} - ${msg}`)
          this.vData = { docs: [], pages: 0, total: 0 }
        })
        .finally(() => {
          this.isLoading = false
        })
    },
    filterVideoFeed(uid) {
      this.query.productId = uid
      this.query.page = 1
      this.fetchVideoFeed()
    },
    searchData(value) {
      const inputVal = document.getElementById('search-video-value')?.value ?? value
      this.searchValue = inputVal
      this.query.page = 1
      this.fetchVideoFeed()
    },
    changePage(page) {
      this.query.page = page
      this.fetchVideoFeed()
    },
    openPreview(video) {
      this.previewVideo = video
    },
    closePreview() {
      this.previewVideo = null
    },
    handleDelete(id) {
      const isConfirm = confirm('Apakah yakin akan menghapus video ini?')
      if (isConfirm) {
        apiServices
          .deleteVideo(id)
          .then(() => {
            this.$toast.success('Successfully deleted video')
            this.fetchVideoFeed()
          })
          .catch((e) => {
            const status = e.response?.status || e.response?.data?.status || 500
            const msg = e.response?.data?.message || e.response?.data?.resp || e.message
            this.$toast.error(`Error : ${status} - ${msg}`)
          })
      }
    },
    handleToggleEnable(param) {
      apiServices
        .updateVideo(param.id, {
          isEnable: param.status,
        })
        .then(() => {
          this.$toast.success(`Video ${param.status ? 'enabled' : 'disabled'}`)
          this.fetchVideoFeed()
        })
        .catch((e) => {
          const status = e.response?.status || e.response?.data?.status || 500
          const msg = e.response?.data?.message || e.response?.data?.resp || e.message
          this.$toast.error(`Error : ${status} - ${msg}`)
        })
    },
  },
}
</script>

<style scoped>
.pills-slot {
  min-width: 0;
  flex: 1 1 auto;
}

.search-box {
  min-width: 240px;
  max-width: 340px;
  width: 100%;
  flex-shrink: 0;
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

.status-badge--active {
  background-color: rgba(34, 197, 94, 0.22);
  border: 1px solid rgba(34, 197, 94, 0.45);
  color: #86efac;
  font-size: 0.7rem;
  font-weight: 600;
}

.status-badge--inactive {
  background-color: rgba(100, 116, 139, 0.35);
  border: 1px solid rgba(148, 163, 184, 0.35);
  color: #cbd5e1;
  font-size: 0.7rem;
  font-weight: 600;
}

.video-modal-backdrop {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.68);
  backdrop-filter: blur(4px);
  z-index: 1050;
}

.video-modal {
  max-width: 680px;
  background-color: #1e2229;
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.preview-frame {
  background-color: rgba(0, 0, 0, 0.45);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.preview-player {
  max-height: 400px;
  background-color: #000;
  outline: none;
}
</style>
