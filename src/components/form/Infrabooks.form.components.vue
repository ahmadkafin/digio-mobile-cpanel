<template>
  <div v-if="isLoading" class="d-flex justify-content-center">
    <span class="loader"></span>
  </div>

  <template v-else>
    <Form
      :key="infrabook?.uuid || 'newInfrabook'"
      :initial-values="formInit"
      ref="formInfrabook"
      class="form has-overlay"
      @submit="submit"
    >
      <div class="overlay" v-show="loading">
        <div class="d-flex justify-content-center">
          <span class="loader"></span>
        </div>
      </div>

      <Field name="uuid" v-slot="{ field }">
        <input v-bind="field" type="text" id="uuid" readonly hidden />
      </Field>

      <div class="d-flex flex-column gap-3">
        <!-- Book Details -->
        <div class="form-section p-3 p-md-4 rounded-3">
          <h6 class="text-light fw-semibold mb-3">Book Details</h6>
          <div class="row g-3 align-items-end">
            <div class="col-12 col-md-5">
              <label class="form-label text-light small fw-semibold" for="name">Book Name</label>
              <Field name="name" v-slot="{ field, meta, errors }">
                <input
                  v-bind="field"
                  type="text"
                  class="form-control dark-control"
                  id="name"
                  placeholder="Enter book name..."
                  :class="{
                    'is-invalid': meta.touched && meta.invalid,
                    'is-valid': meta.touched && meta.valid,
                  }"
                />
                <small v-if="meta.touched && errors[0]" class="text-danger">{{ errors[0] }}</small>
              </Field>
            </div>

            <div class="col-12 col-md-3">
              <label class="form-label text-light small fw-semibold" for="book_type">Book Type</label>
              <Field name="book_type" v-slot="{ field, meta, errors }">
                <select
                  v-bind="field"
                  id="book_type"
                  class="form-select dark-control"
                  :class="{
                    'is-invalid': meta.touched && meta.invalid,
                    'is-valid': meta.touched && meta.valid,
                  }"
                >
                  <option value="work_book">Work Book</option>
                  <option value="infra_book">Infra Book</option>
                </select>
                <small v-if="meta.touched && errors[0]" class="text-danger">{{ errors[0] }}</small>
              </Field>
            </div>

            <div class="col-12 col-md-4">
              <label
                class="toggle-box d-flex align-items-center gap-2 p-2 px-3 rounded-2 w-100 mb-0"
                for="autoPoster"
              >
                <input
                  class="form-check-input m-0 flex-shrink-0"
                  type="checkbox"
                  id="autoPoster"
                  v-model="autoPoster"
                />
                <span class="text-light small">Generate poster dari PDF</span>
              </label>
            </div>
          </div>
        </div>

        <!-- File Uploads -->
        <div class="form-section p-3 p-md-4 rounded-3">
          <h6 class="text-light fw-semibold mb-3">Documents &amp; Poster</h6>
          <div class="row g-3">
            <div class="col-12 col-md-6">
              <label class="form-label text-light small fw-semibold">File PDF</label>
              <Field name="file_path" v-slot="{ meta }">
                <input
                  class="form-control dark-control"
                  type="file"
                  accept="application/pdf"
                  @change="onPdfSelected"
                  :class="{
                    'is-invalid': meta.touched && meta.invalid,
                    'is-valid': meta.touched && meta.valid,
                  }"
                />
              </Field>
              <small v-if="pdfError" class="text-danger d-block mt-1">{{ pdfError }}</small>
              <small v-else class="helper-text d-block mt-1">Format: PDF.</small>
            </div>

            <div class="col-12 col-md-6" v-if="!autoPoster">
              <label class="form-label text-light small fw-semibold">Poster (Image)</label>
              <Field name="poster_path" v-slot="{ meta }">
                <input
                  class="form-control dark-control"
                  type="file"
                  accept="image/*"
                  :disabled="autoPoster"
                  @change="onImageSelected"
                  :class="{
                    'is-invalid': meta.touched && !imageFile && !imagePreviewUrl,
                    'is-valid': imageFile || imagePreviewUrl,
                  }"
                />
              </Field>
              <small class="helper-text d-block mt-1">
                Pilih gambar poster secara manual jika tidak generate dari PDF.
              </small>
            </div>
          </div>
        </div>

        <!-- Previews -->
        <div class="form-section p-3 p-md-4 rounded-3" v-if="pdfObjectUrl || imagePreviewUrl">
          <h6 class="text-light fw-semibold mb-3">Preview</h6>
          <div class="row g-3">
            <div class="col-12 col-md-6" v-if="pdfObjectUrl">
              <div class="helper-text small mb-2">Preview PDF</div>
              <div class="ratio ratio-16x9 preview-frame rounded-3 overflow-hidden">
                <iframe :src="pdfObjectUrl" style="border: 0"></iframe>
              </div>
            </div>

            <div class="col-12 col-md-6" v-if="imagePreviewUrl">
              <div class="helper-text small mb-2">Preview Poster</div>
              <div class="preview-frame rounded-3 p-2 d-flex align-items-center justify-content-center">
                <img
                  :src="imagePreviewUrl"
                  alt="poster preview"
                  class="preview-poster rounded-2"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- Submit -->
        <div class="d-flex justify-content-end pt-1">
          <button
            type="submit"
            class="btn btn-primary px-4 py-2 fw-semibold d-inline-flex align-items-center gap-2"
            :disabled="isSubmit || loading"
          >
            <span v-if="loading" class="spinner-border spinner-border-sm" role="status"></span>
            <span>Simpan</span>
          </button>
        </div>
      </div>
    </Form>
  </template>
</template>

<script>
import { Form, Field, ErrorMessage } from 'vee-validate'

import * as pdfjsLib from 'pdfjs-dist'
import PdfWorker from 'pdfjs-dist/build/pdf.worker.min.mjs?worker&inline'
import apiServices from '@/services/api.services'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'

pdfjsLib.GlobalWorkerOptions.workerPort = new PdfWorker()

export default {
  name: 'InfrabooksFormComponents',
  props: ['isLoading', 'infrabook'],
  components: { Form, Field, ErrorMessage },
  data() {
    return {
      autoPoster: false,
      pdfObjectUrl: null,
      pdfArrayBuffer: null,
      pdfFileName: 'document.pdf',
      imageFile: null,
      imagePreviewUrl: null,
      pdfError: null,
      pdfBaseUrl: `${baseUrl}/static/doc`,
      imageBaseUrl: `${baseUrl}/static/images/infra`,
      type: this.$route.params.uuid,
      isSubmit: false,
      loading: false,
    }
  },

  computed: {
    formInit() {
      const routeBookType = this.$route?.query?.book_type
      const defaultType = routeBookType === 'infra_book' ? 'infra_book' : 'work_book'
      return {
        uuid: this.infrabook?.uuid ?? '',
        name: this.infrabook?.name ?? '',
        book_type: this.infrabook?.book_type || defaultType,
        poster_path: null,
        file_path: null,
      }
    },
  },
  watch: {
    infrabook: {
      immediate: true,
      handler() {
        this.prefillFromInfrabook()
      },
    },
    async autoPoster(val) {
      this.pdfError = null
      if (val) {
        if (this.pdfArrayBuffer && this.pdfArrayBuffer.byteLength > 0) {
          await this.generatePosterFromPdf(
            this.pdfFileName || this.extractNameFromUrl(this.pdfObjectUrl || 'document.pdf'),
          )
        } else if (this.pdfObjectUrl) {
          try {
            const res = await fetch(this.pdfObjectUrl, {
              mode: 'cors',
            })
            if (!res.ok) throw new Error(`HTTP ${res.status}`)
            this.pdfArrayBuffer = await res.arrayBuffer()
            await this.generatePosterFromPdf(this.extractNameFromUrl(this.pdfObjectUrl))
          } catch (e) {
            console.error('Fetch PDF for poster failed:', e)
            this.pdfError =
              'Tidak bisa mengambil PDF untuk generate poster (CORS). Pilih PDF ulang.'
          }
        } else {
          this.pdfError = 'Pilih file PDF terlebih dahulu untuk generate poster.'
        }
      } else {
        this.imagePreviewUrl = this.buildUrl(
          this.infrabook?.poster_path || this.infrabook?.image || null,
          this.imageBaseUrl,
        )
        this.imageFile = null
        this.$refs.formInfrabook?.setFieldValue?.('poster_path', null)
      }
    },
  },

  methods: {
    prefillFromInfrabook() {
      const book = this.infrabook || {}
      const pdfPath = book.file_path || book.pdf || book.file || null
      if (pdfPath) {
        this.setPdfPreviewUrl(this.buildUrl(pdfPath, this.pdfBaseUrl))
      } else {
        this.setPdfPreviewUrl(null)
      }

      const posterPath = book.poster_path || book.image || null
      this.imagePreviewUrl = this.buildUrl(posterPath, this.imageBaseUrl)
      this.imageFile = null
      this.pdfArrayBuffer = null
      this.pdfFileName = pdfPath ? this.extractNameFromUrl(pdfPath) : 'document.pdf'
      this.pdfError = null
    },

    setPdfPreviewUrl(url) {
      if (this.pdfObjectUrlIsBlob && this.pdfObjectUrl) {
        URL.revokeObjectURL(this.pdfObjectUrl)
      }
      this.pdfObjectUrl = url
      this.pdfObjectUrlIsBlob = url?.startsWith('blob:')
    },

    isAbsoluteUrl(u) {
      return typeof u === 'string' && /^https?:\/\//i.test(u)
    },
    buildUrl(path, base) {
      if (!path) return null
      if (path.startsWith('blob:') || path.startsWith('data:') || this.isAbsoluteUrl(path)) {
        return path
      }
      if (!base) return encodeURI(path)
      const joined = base.replace(/\/$/, '') + '/' + String(path).replace(/^\//, '')
      return encodeURI(joined)
    },
    extractNameFromUrl(u) {
      try {
        const url = new URL(u)
        return url.pathname.split('/').pop() || 'document.pdf'
      } catch (_) {
        return 'document.pdf'
      }
    },
    async onPdfSelected(e) {
      this.pdfError = null
      const file = e.target.files?.[0]
      if (!file) return

      const isPdf =
        file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf')
      if (!isPdf) {
        this.pdfError = 'File harus berformat PDF.'
        return
      }
      this.pdfFileName = file.name
      this.$refs.formInfrabook?.setFieldValue?.('file_path', file)
      const blobUrl = URL.createObjectURL(file)
      this.setPdfPreviewUrl(blobUrl)
      this.pdfArrayBuffer = await file.arrayBuffer()

      if (this.autoPoster) {
        await this.generatePosterFromPdf(file.name)
      }
    },
    async generatePosterFromPdf(originalPdfName = 'document.pdf') {
      this.pdfError = null
      if (!this.pdfArrayBuffer || this.pdfArrayBuffer.byteLength === 0) {
        this.pdfError = 'File PDF belum tersedia. Silakan pilih ulang file PDF.'
        return
      }
      try {
        // Clone buffer so pdfjs-dist worker transfer does not detach our stored ArrayBuffer
        const dataCopy = new Uint8Array(this.pdfArrayBuffer).slice()
        const loadingTask = pdfjsLib.getDocument({ data: dataCopy })
        const pdf = await loadingTask.promise
        const page = await pdf.getPage(1)

        const desiredWidth = 1200
        const viewport = page.getViewport({ scale: 1 })
        const scale = desiredWidth / viewport.width
        const scaledViewport = page.getViewport({ scale })

        const canvas = document.createElement('canvas')
        const ctx = canvas.getContext('2d')
        canvas.width = Math.floor(scaledViewport.width)
        canvas.height = Math.floor(scaledViewport.height)

        await page.render({ canvas, canvasContext: ctx, viewport: scaledViewport }).promise

        const dataUrl = canvas.toDataURL('image/jpeg', 0.9)
        this.imagePreviewUrl = dataUrl

        const fileName = originalPdfName.replace(/\.pdf$/i, '') + '_page1.jpg'
        const posterFile = this.dataURLtoFile(dataUrl, fileName, 'image/jpeg')

        this.$refs.formInfrabook?.setFieldValue?.('poster_path', posterFile)
        this.imageFile = posterFile
      } catch (err) {
        console.error('generatePosterFromPdf error:', err)
        this.pdfError = `Gagal men-generate poster dari PDF${err?.message ? ` (${err.message})` : '.'}`
      }
    },

    // ---------- Poster manual dipilih ----------
    onImageSelected(e) {
      const file = e.target.files?.[0]
      if (!file) return
      if (!file.type.startsWith('image/')) {
        this.pdfError = 'Poster harus berupa gambar (JPG/PNG).'
        return
      }
      this.imageFile = file
      this.$refs.formInfrabook?.setFieldValue?.('poster_path', file)

      const reader = new FileReader()
      reader.onload = () => (this.imagePreviewUrl = reader.result)
      reader.readAsDataURL(file)
    },

    dataURLtoFile(dataurl, filename, mime = 'image/jpeg') {
      const arr = dataurl.split(',')
      const bstr = atob(arr[1])
      let n = bstr.length
      const u8arr = new Uint8Array(n)
      while (n--) u8arr[n] = bstr.charCodeAt(n)
      return new File([u8arr], filename, { type: mime })
    },

    // ---------- Submit ----------
    async submit(values, { resetForm }) {
      this.loading = true
      const vals = this.$refs.formInfrabook.getValues()
      const fd = new FormData()
      fd.append('uuid', vals.uuid || '')
      fd.append('name', vals.name || '')
      fd.append('book_type', vals.book_type || 'work_book')
      if (vals.file_path instanceof File) fd.append('file_path', vals.file_path)
      if (vals.poster_path instanceof File) fd.append('poster_path', vals.poster_path)
      if (this.type === 'add') {
        this.apiAdd(fd, resetForm)
      } else {
        this.apiUpdate(fd, resetForm)
      }
    },

    async apiAdd(data) {
      apiServices
        .createInfrabook(data)
        .then((res) => {
          this.loading = false
          this.isSubmit = false
          this.$toast.success('201 : Sukses menambahkan infrabooks')
          this.$router.go(-1)
        })
        .catch((e) => {
          this.isSubmit = false
          this.loading = false
          const eMessage = `Error : ${e.response.data.status} - ${e.response.data.message}`
          // console.log(e)
          this.$toast.error(eMessage)
        })
    },
    async apiUpdate(data) {
      apiServices
        .updateInfrabook(data)
        .then((res) => {
          this.loading = false
          this.isSubmit = false
          this.$toast.success('201 : Sukses update infrabooks')
          this.$router.go(-2)
        })
        .catch((e) => {
          this.isSubmit = false
          this.loading = false
          const eMessage = `Error : ${e.response.status} - ${e.response.data.code} - ${e.response.data.data}`
          // console.log(e)
          this.$toast.error(eMessage)
        })
    },
  },

  beforeUnmount() {
    if (this.pdfObjectUrlIsBlob && this.pdfObjectUrl) URL.revokeObjectURL(this.pdfObjectUrl)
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
}

.form .overlay {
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

.dark-control option {
  background-color: #1e2229;
  color: #fff;
}

.toggle-box {
  cursor: pointer;
  background-color: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.14);
  min-height: 38px;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}

.toggle-box:hover {
  background-color: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.25);
}

.helper-text {
  color: rgba(255, 255, 255, 0.55);
  font-size: 0.8rem;
}

.preview-frame {
  background-color: rgba(0, 0, 0, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.preview-poster {
  max-height: 320px;
  width: auto;
  max-width: 100%;
  object-fit: contain;
}
</style>
