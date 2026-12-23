<template>
  <form @submit.prevent="submit" class="form has-overlay">
    <div class="overlay" v-show="isLoadingSubmit">
      <div class="d-flex justify-content-center">
        <span class="loader"></span>
      </div>
    </div>

    <div class="d-flex flex-column gap-3">
      <!-- Video Details -->
      <div class="form-section p-3 p-md-4 rounded-3">
        <h6 class="text-light fw-semibold mb-3">Video Details</h6>
        <div class="row g-3">
          <div class="col-12 col-md-6">
            <label for="product_id" class="form-label text-light small fw-semibold">Product</label>
            <select
              v-model="formData.product_id"
              class="form-select dark-control"
              id="product_id"
              :disabled="isLoadingData"
            >
              <option value="" disabled>Select Product...</option>
              <option v-for="cat in categories" :key="cat.uid || cat.id" :value="cat.uid || cat.id">
                {{ cat.name }}
              </option>
            </select>
          </div>

          <!-- Video Name -->
          <div class="col-12 col-md-6">
            <label for="video_name" class="form-label text-light small fw-semibold"
              >Video Name</label
            >
            <input
              v-model="formData.video_name"
              type="text"
              class="form-control dark-control"
              id="video_name"
              placeholder="Enter video name..."
            />
          </div>

          <!-- Video Description -->
          <div class="col-12">
            <label for="video_description" class="form-label text-light small fw-semibold">
              Video Description
            </label>
            <textarea
              v-model="formData.video_description"
              class="form-control dark-control"
              id="video_description"
              rows="4"
              placeholder="Enter video description..."
            ></textarea>
          </div>
        </div>
      </div>

      <!-- Media Uploads -->
      <div class="form-section p-3 p-md-4 rounded-3">
        <h6 class="text-light fw-semibold mb-3">Media Uploads</h6>
        <div class="row g-3">
          <!-- Thumbnail Upload & Preview -->
          <div class="col-12 col-md-6">
            <label class="form-label text-light small fw-semibold">Thumbnail Image</label>
            <div
              class="upload-box rounded-3 p-2 d-flex align-items-center justify-content-center text-center"
              @click="$refs.thumbnailInput.click()"
            >
              <img
                v-if="thumbnailPreview"
                :src="thumbnailPreview"
                alt="Thumbnail preview"
                class="img-fluid rounded-2 preview-media"
              />
              <div v-else class="d-flex flex-column align-items-center justify-content-center py-4">
                <div class="state-icon mb-2">
                  <font-awesome-icon :icon="['fas', 'image']" />
                </div>
                <span class="text-light small fw-semibold">Click to upload thumbnail</span>
                <span class="helper-text mt-1">JPG, PNG, or WEBP</span>
              </div>
            </div>
            <input
              ref="thumbnailInput"
              type="file"
              class="d-none"
              accept="image/*"
              @change="onThumbnailChange"
            />
            <div class="d-grid mt-2" v-if="thumbnailPreview">
              <button
                type="button"
                class="btn btn-sm btn-change-media d-inline-flex align-items-center justify-content-center gap-2"
                @click="$refs.thumbnailInput.click()"
              >
                <font-awesome-icon :icon="['fas', 'image']" />
                <span>Change Thumbnail</span>
              </button>
            </div>
          </div>

          <!-- Video Upload & Preview -->
          <div class="col-12 col-md-6">
            <label class="form-label text-light small fw-semibold">Video File</label>
            <div
              class="upload-box rounded-3 p-2 d-flex align-items-center justify-content-center text-center"
              @click="!videoPreview && $refs.videoInput.click()"
            >
              <video
                v-if="videoPreview"
                :src="videoPreview"
                controls
                class="w-100 rounded-2 preview-media"
              ></video>
              <div v-else class="d-flex flex-column align-items-center justify-content-center py-4">
                <div class="state-icon mb-2">
                  <font-awesome-icon :icon="['fas', 'film']" />
                </div>
                <span class="text-light small fw-semibold">Click to upload video</span>
                <span class="helper-text mt-1">MP4, WEBM, or MOV</span>
              </div>
            </div>
            <input
              ref="videoInput"
              type="file"
              class="d-none"
              accept="video/*"
              @change="onVideoChange"
            />
            <div class="d-grid mt-2" v-if="videoPreview">
              <button
                type="button"
                class="btn btn-sm btn-change-media d-inline-flex align-items-center justify-content-center gap-2"
                @click="$refs.videoInput.click()"
              >
                <font-awesome-icon :icon="['fas', 'film']" />
                <span>Change Video</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Submit -->
      <div class="d-flex justify-content-end pt-1">
        <button
          type="submit"
          class="btn btn-primary px-4 py-2 fw-semibold d-inline-flex align-items-center gap-2"
          :disabled="isLoadingSubmit"
        >
          <span
            v-if="isLoadingSubmit"
            class="spinner-border spinner-border-sm"
            role="status"
            aria-hidden="true"
          ></span>
          <span>Submit Video</span>
        </button>
      </div>
    </div>
  </form>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'
import apiServices from '@/services/api.services'

export default {
  name: 'VideoDetailFormComponents',
  components: { FontAwesomeIcon },
  props: {
    initialData: {
      type: Object,
      default: () => null,
    },
  },
  data() {
    return {
      formData: {
        product_id: '',
        video_name: '',
        video_description: '',
        product_thumbnail_video: null,
        product_video: null,
      },
      thumbnailPreview: '',
      videoPreview: '',
      categories: [],
      isLoadingData: false,
      isLoadingSubmit: false,
    }
  },
  mounted() {
    this.initForm()
    this.fetchCategories()
  },
  watch: {
    initialData: {
      deep: true,
      handler() {
        this.initForm()
      },
    },
  },
  methods: {
    fetchCategories() {
      this.isLoadingData = true
      apiServices
        .getProductsCategories()
        .then((res) => {
          this.categories = Array.isArray(res.data?.data) ? res.data.data : []
        })
        .catch(() => {
          this.categories = []
        })
        .finally(() => {
          this.isLoadingData = false
        })
    },
    initForm() {
      if (this.initialData) {
        this.formData.product_id = this.initialData.product_id || ''
        this.formData.video_name = this.initialData.video_name || ''
        this.formData.video_description = this.initialData.video_description || ''

        if (this.initialData.video_thumbnail_path) {
          this.thumbnailPreview = `${baseUrl}/${this.initialData.video_thumbnail_path}`
        }
        if (this.initialData.video_path) {
          this.videoPreview = `${baseUrl}/${this.initialData.video_path}`
        }
      }
    },
    revokePreviews() {
      if (this.thumbnailPreview.startsWith('blob:')) {
        URL.revokeObjectURL(this.thumbnailPreview)
      }
      if (this.videoPreview.startsWith('blob:')) {
        URL.revokeObjectURL(this.videoPreview)
      }
    },
    onThumbnailChange(e) {
      const file = e.target.files?.[0]
      if (file) {
        this.formData.product_thumbnail_video = file
        if (this.thumbnailPreview.startsWith('blob:')) URL.revokeObjectURL(this.thumbnailPreview)
        this.thumbnailPreview = URL.createObjectURL(file)
      }
    },
    onVideoChange(e) {
      const file = e.target.files?.[0]
      if (file) {
        this.formData.product_video = file
        if (this.videoPreview.startsWith('blob:')) URL.revokeObjectURL(this.videoPreview)
        this.videoPreview = URL.createObjectURL(file)
      }
    },
    async submit() {
      this.isLoadingSubmit = true

      const fData = new FormData()
      fData.append('product_id', this.formData.product_id)
      fData.append('video_name', this.formData.video_name)
      fData.append('video_description', this.formData.video_description)

      if (this.initialData?.id) {
        fData.append('id', this.initialData.id)
      }

      if (this.formData.product_thumbnail_video instanceof File) {
        fData.append('product_thumbnail_video', this.formData.product_thumbnail_video)
      }

      if (this.formData.product_video instanceof File) {
        fData.append('product_video', this.formData.product_video)
      }

      let apiCall
      if (this.initialData?.id) {
        apiCall = apiServices.updateVideo(this.initialData.id, fData)
      } else {
        apiCall = apiServices.createVideo(fData)
      }

      await apiCall
        .then(() => {
          this.$toast.success('Success save video')
        })
        .catch((e) => {
          this.$toast.error(e.response?.data?.message || e.message || 'Error saving video')
        })
        .finally(() => {
          this.isLoadingSubmit = false
        })
    },
  },
  unmounted() {
    this.revokePreviews()
  },
}
</script>

<style scoped>
.form.has-overlay {
  position: relative;
  overflow: hidden;
}

.form .overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.55);
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: all;
  backdrop-filter: blur(2px);
  opacity: 1;
  transition: opacity 0.2s ease;
}

.form .overlay[style*='display: none'] {
  opacity: 0;
}

.form-section {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
}

.dark-control {
  background-color: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.14);
  color: #fff;
}

.dark-control::placeholder {
  color: rgba(255, 255, 255, 0.45);
}

.dark-control:focus {
  background-color: rgba(255, 255, 255, 0.1);
  border-color: #0d6efd;
  color: #fff;
  box-shadow: none;
}

.dark-control:disabled {
  background-color: rgba(255, 255, 255, 0.03);
  color: rgba(255, 255, 255, 0.45);
}

.dark-control option {
  background-color: #1e2229;
  color: #fff;
}

.upload-box {
  min-height: 220px;
  cursor: pointer;
  background-color: rgba(0, 0, 0, 0.35);
  border: 1px dashed rgba(255, 255, 255, 0.18);
  transition:
    border-color 0.15s ease,
    background-color 0.15s ease;
}

.upload-box:hover {
  border-color: rgba(255, 255, 255, 0.35);
  background-color: rgba(255, 255, 255, 0.04);
}

.preview-media {
  max-height: 250px;
  object-fit: contain;
  outline: none;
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

.helper-text {
  color: rgba(255, 255, 255, 0.55);
  font-size: 0.8rem;
}

.btn-change-media {
  background-color: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #e2e8f0;
  transition: all 0.15s ease;
}

.btn-change-media:hover {
  background-color: rgba(255, 255, 255, 0.14);
  border-color: rgba(255, 255, 255, 0.28);
  color: #fff;
}
</style>
