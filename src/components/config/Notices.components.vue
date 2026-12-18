<template>
  <div class="notices-wrapper">
    <!-- Search Bar -->
    <div class="d-flex align-items-center justify-content-between mb-4">
      <div class="search-box">
        <div class="input-group">
          <span class="input-group-text search-addon border-end-0">
            <font-awesome-icon :icon="['fas', 'magnifying-glass']" />
          </span>
          <input
            type="text"
            class="form-control search-input border-start-0"
            placeholder="Search notices..."
            id="search-notice-value"
            :value="searchValue"
            v-debounce:500ms="searchData"
          />
        </div>
      </div>
    </div>

    <!-- Loading Skeletons -->
    <div class="row g-3" v-if="isLoading">
      <div class="col-12 col-sm-6 col-lg-4" v-for="n in 3" :key="'skeleton-' + n">
        <div class="notice-card rounded-3 overflow-hidden h-100" aria-hidden="true">
          <div class="placeholder-glow">
            <div class="placeholder w-100 bg-secondary" style="height: 190px; opacity: 0.18"></div>
          </div>
          <div class="p-3">
            <p class="placeholder-glow mb-3">
              <span class="placeholder col-8 rounded"></span>
              <span class="placeholder col-5 rounded"></span>
            </p>
            <div class="d-flex gap-2 placeholder-glow">
              <span class="placeholder col-4 rounded py-3"></span>
              <span class="placeholder col-4 rounded py-3"></span>
              <span class="placeholder col-4 rounded py-3"></span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Empty State -->
    <div v-else-if="noData || notices.length === 0" class="state-panel text-center py-5 px-3 rounded-3">
      <div class="state-icon mx-auto mb-3">
        <font-awesome-icon :icon="['fas', 'bell']" />
      </div>
      <h6 class="text-light fw-semibold mb-1">{{ noData ? 'No Data' : 'No Notices Found' }}</h6>
      <p class="text-secondary small mb-0">
        {{ noData ? 'There are no notices available yet.' : 'Try adjusting your search query.' }}
      </p>
    </div>

    <!-- Notice Cards Grid -->
    <template v-else>
      <div class="row g-3">
        <div
          class="col-12 col-sm-6 col-lg-4"
          v-for="item in notices"
          :key="item.id || item"
        >
          <div class="notice-card rounded-3 overflow-hidden h-100 d-flex flex-column">
            <div class="poster-wrapper position-relative">
              <img
                v-if="item.type === 'image' && item.image"
                :src="resolveImageUrl(item.image)"
                class="poster-img w-100 h-100"
                :alt="item.captions || 'notice image'"
                @error="onImgError($event, item.image)"
              />
              <div
                v-else
                class="poster-fallback w-100 h-100 d-flex align-items-center justify-content-center px-3 text-center"
              >
                <span class="fw-semibold text-light opacity-75 clamp-3">
                  {{ item.captions || 'Text Notice' }}
                </span>
              </div>

              <span class="badge type-badge position-absolute top-0 start-0 m-2 text-uppercase">
                {{ item.type || 'text' }}
              </span>
              <span
                class="badge position-absolute top-0 end-0 m-2"
                :class="item.isActive ? 'status-badge--active' : 'status-badge--inactive'"
              >
                {{ item.isActive ? 'Active' : 'Inactive' }}
              </span>
            </div>

            <div class="p-3 d-flex flex-column flex-grow-1">
              <p class="notice-caption small clamp-4 mb-3">
                {{ item.captions || '-' }}
              </p>

              <div v-if="getNoticeAction(item)" class="action-meta p-2 rounded-2 mb-3 small">
                <div class="text-truncate">
                  <span class="text-secondary">Target:</span>
                  <span class="text-light ms-1">{{ getNoticeAction(item).target }}</span>
                </div>
                <div
                  v-if="getNoticeAction(item).title || getNoticeAction(item).name"
                  class="text-truncate"
                >
                  <span class="text-secondary">Title:</span>
                  <span class="text-light ms-1">
                    {{ getNoticeAction(item).title || getNoticeAction(item).name }}
                  </span>
                </div>
                <div v-if="getNoticeAction(item).button_label" class="text-truncate">
                  <span class="text-secondary">Button:</span>
                  <span class="text-light ms-1">{{ getNoticeAction(item).button_label }}</span>
                </div>
              </div>

              <div class="d-flex gap-2 mt-auto pt-2 border-top border-secondary border-opacity-25">
                <button
                  type="button"
                  class="btn btn-sm btn-action-edit flex-fill d-inline-flex align-items-center justify-content-center gap-1"
                  @click="goToForm(item)"
                  title="Update"
                >
                  <font-awesome-icon :icon="['fas', 'pencil']" />
                  <span>Edit</span>
                </button>
                <button
                  type="button"
                  class="btn btn-sm flex-fill d-inline-flex align-items-center justify-content-center gap-1"
                  :class="item.isActive ? 'btn-action-deactivate' : 'btn-action-activate'"
                  @click="apiSwitch(item)"
                  :title="item.isActive ? 'Deactivate' : 'Activate'"
                >
                  <font-awesome-icon :icon="['fas', item.isActive ? 'eye-slash' : 'check']" />
                  <span>{{ item.isActive ? 'Disable' : 'Enable' }}</span>
                </button>
                <button
                  type="button"
                  class="btn btn-sm btn-action-delete d-inline-flex align-items-center justify-content-center px-2"
                  @click="apiDelete(item.id)"
                  title="Delete"
                >
                  <font-awesome-icon :icon="['fas', 'trash']" />
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Pagination -->
      <div class="d-flex justify-content-center mt-4" v-if="totalPages >= 1">
        <nav aria-label="Notice Pagination">
          <ul class="pagination pagination-sm dark-pagination mb-0 gap-1">
            <li class="page-item" :class="{ disabled: currentPage <= 1 }">
              <button class="page-link rounded-2" @click="changePage(currentPage - 1)">
                Previous
              </button>
            </li>
            <li
              class="page-item"
              v-for="page in totalPages"
              :key="page"
              :class="{ active: currentPage === page }"
            >
              <button class="page-link rounded-2" @click="changePage(page)">{{ page }}</button>
            </li>
            <li class="page-item" :class="{ disabled: currentPage >= totalPages }">
              <button class="page-link rounded-2" @click="changePage(currentPage + 1)">
                Next
              </button>
            </li>
          </ul>
        </nav>
      </div>
    </template>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'

export default {
  name: 'NoticesComponents',
  components: { FontAwesomeIcon },
  props: {
    notices: {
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
    currentPage: {
      type: Number,
      default: 1,
    },
    totalPages: {
      type: Number,
      default: 0,
    },
  },
  data() {
    return {
      searchValue: '',
      baseUrl,
    }
  },
  methods: {
    changePage(page) {
      if (page >= 1 && page <= this.totalPages && page !== this.currentPage) {
        this.$emit('changePage', page)
      }
    },
    searchData() {
      const el = document.getElementById('search-notice-value')
      const value = el ? el.value : ''
      this.searchValue = value
      this.$emit('searchData', value)
    },
    getNoticeAction(item) {
      if (!item) return null
      const act = item.actions || item.action || item.NoticeAction || item.notice_action || null
      if (Array.isArray(act)) return act[0] || null
      if (typeof act === 'string') {
        try {
          return JSON.parse(act)
        } catch (_) {
          return null
        }
      }
      if (act && typeof act === 'object' && act.target) return act
      if (item.target) {
        return {
          target: item.target,
          target_id: item.target_id,
          name: item.name,
          title: item.title,
          url: item.url,
          button_label: item.button_label,
          params: item.params,
        }
      }
      return null
    },
    resolveImageUrl(img) {
      if (!img) return ''
      if (/^https?:\/\//i.test(img) || img.startsWith('blob:') || img.startsWith('data:')) {
        return img
      }
      const clean = String(img).replace(/^\//, '')
      if (clean.startsWith('static/')) {
        return `${this.baseUrl}/${clean}`
      }
      return `${this.baseUrl}/static/notice/${clean}`
    },
    onImgError(event, img) {
      if (!img || event.target.dataset.fallbackTried) return
      event.target.dataset.fallbackTried = 'true'
      const clean = String(img).replace(/^\//, '')
      event.target.src = `${this.baseUrl}/${clean}`
    },
    goToForm(item) {
      this.$emit('goTo', item)
    },
    apiSwitch(item) {
      this.$emit('apiSwitch', item)
    },
    apiDelete(id) {
      this.$emit('apiDelete', id)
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

.notice-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.notice-card:hover {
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

.notice-card:hover .poster-img {
  transform: scale(1.03);
}

.poster-fallback {
  background: linear-gradient(135deg, rgba(13, 110, 253, 0.14), rgba(255, 255, 255, 0.02));
}

.type-badge {
  background-color: rgba(15, 23, 42, 0.78);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #e2e8f0;
  font-size: 0.7rem;
  font-weight: 600;
}

.status-badge--active {
  background-color: rgba(34, 197, 94, 0.22);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(34, 197, 94, 0.45);
  color: #86efac;
  font-size: 0.7rem;
  font-weight: 600;
}

.status-badge--inactive {
  background-color: rgba(100, 116, 139, 0.35);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(148, 163, 184, 0.35);
  color: #cbd5e1;
  font-size: 0.7rem;
  font-weight: 600;
}

.notice-caption {
  color: rgba(255, 255, 255, 0.85);
  line-height: 1.45;
}

.action-meta {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.clamp-3 {
  display: -webkit-box;
  line-clamp: 3;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.clamp-4 {
  display: -webkit-box;
  line-clamp: 4;
  -webkit-line-clamp: 4;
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

.btn-action-activate {
  color: #4ade80;
  background-color: rgba(74, 222, 128, 0.1);
  border: 1px solid rgba(74, 222, 128, 0.25);
  transition: all 0.15s ease;
}

.btn-action-activate:hover {
  background-color: rgba(74, 222, 128, 0.2);
  border-color: rgba(74, 222, 128, 0.45);
  color: #bbf7d0;
}

.btn-action-deactivate {
  color: #94a3b8;
  background-color: rgba(148, 163, 184, 0.1);
  border: 1px solid rgba(148, 163, 184, 0.25);
  transition: all 0.15s ease;
}

.btn-action-deactivate:hover {
  background-color: rgba(148, 163, 184, 0.2);
  border-color: rgba(148, 163, 184, 0.45);
  color: #e2e8f0;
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

.dark-pagination .page-link {
  background-color: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.12);
  color: rgba(255, 255, 255, 0.78);
}

.dark-pagination .page-link:hover {
  background-color: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.dark-pagination .page-item.active .page-link {
  background-color: #0d6efd;
  border-color: #0d6efd;
  color: #fff;
}

.dark-pagination .page-item.disabled .page-link {
  background-color: rgba(255, 255, 255, 0.02);
  color: rgba(255, 255, 255, 0.3);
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
