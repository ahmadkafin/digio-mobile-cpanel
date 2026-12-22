<template>
  <div class="infrabooks-wrapper">
    <!-- Tabs & Search Bar -->
    <div
      class="d-flex flex-column flex-md-row align-items-md-center justify-content-between gap-3 mb-4"
    >
      <div class="tab-switcher d-inline-flex p-1 rounded-3" role="tablist">
        <button
          type="button"
          role="tab"
          class="tab-btn btn btn-sm px-3 py-2 rounded-2 fw-semibold d-inline-flex align-items-center gap-2"
          :class="activeTab === 'work_book' ? 'tab-btn--active' : 'tab-btn--inactive'"
          :aria-selected="activeTab === 'work_book'"
          @click="selectTab('work_book')"
        >
          <font-awesome-icon :icon="['fas', 'book']" />
          <span>Work Book</span>
        </button>
        <button
          type="button"
          role="tab"
          class="tab-btn btn btn-sm px-3 py-2 rounded-2 fw-semibold d-inline-flex align-items-center gap-2"
          :class="activeTab === 'infra_book' ? 'tab-btn--active' : 'tab-btn--inactive'"
          :aria-selected="activeTab === 'infra_book'"
          @click="selectTab('infra_book')"
        >
          <font-awesome-icon :icon="['fas', 'layer-group']" />
          <span>Infra Book</span>
        </button>
      </div>

      <div
        class="d-flex flex-column flex-sm-row align-items-stretch align-items-sm-center gap-2 ms-md-auto"
      >
        <button
          v-if="activeTab === 'infra_book' && canManageAccess"
          type="button"
          class="btn btn-sm btn-manage-access d-inline-flex align-items-center justify-content-center gap-2 px-3 py-2 rounded-2 fw-semibold text-nowrap"
          @click="openAccessModal"
        >
          <font-awesome-icon :icon="['fas', 'people-group']" />
          <span>Manage Access</span>
          <span class="badge bg-primary bg-opacity-75 rounded-pill">{{
            allowedGroups.length
          }}</span>
        </button>

        <div class="search-box">
          <div class="input-group">
            <span class="input-group-text search-addon border-end-0">
              <font-awesome-icon :icon="['fas', 'magnifying-glass']" />
            </span>
            <input
              type="text"
              class="form-control search-input border-start-0"
              placeholder="Search books..."
              id="search-value"
              :value="searchValue"
              v-debounce:500ms="searchData"
            />
          </div>
        </div>
      </div>
    </div>

    <!-- Loading Skeletons -->
    <div class="row g-3" v-if="isLoading">
      <div class="col-12 col-sm-6 col-lg-4" v-for="n in 3" :key="'skeleton-' + n">
        <div class="book-card rounded-3 overflow-hidden h-100" aria-hidden="true">
          <div class="placeholder-glow">
            <div class="placeholder w-100 bg-secondary" style="height: 190px; opacity: 0.18"></div>
          </div>
          <div class="p-3">
            <h5 class="placeholder-glow mb-3">
              <span class="placeholder col-8 rounded"></span>
            </h5>
            <div class="d-flex gap-2 placeholder-glow">
              <span class="placeholder col-6 rounded py-3"></span>
              <span class="placeholder col-6 rounded py-3"></span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Forbidden State (403 on Infra Book) -->
    <div v-else-if="isForbidden" class="state-panel text-center py-5 px-3 rounded-3">
      <div class="state-icon state-icon--warn mx-auto mb-3">
        <font-awesome-icon :icon="['fas', 'lock']" />
      </div>
      <h6 class="text-light fw-semibold mb-1">Access Restricted</h6>
      <p class="text-secondary small mb-0">You don't have permission to view Infra Book.</p>
    </div>

    <!-- Empty State -->
    <div
      v-else-if="noData || infrabooks.length === 0"
      class="state-panel text-center py-5 px-3 rounded-3"
    >
      <div class="state-icon mx-auto mb-3">
        <font-awesome-icon :icon="['fas', 'book-open']" />
      </div>
      <h6 class="text-light fw-semibold mb-1">No Data</h6>
      <p class="text-secondary small mb-0">
        No books found in {{ activeTab === 'infra_book' ? 'Infra Book' : 'Work Book' }}.
      </p>
    </div>

    <!-- Book Cards Grid -->
    <div class="row g-3" v-else>
      <div
        class="col-12 col-sm-6 col-lg-4"
        v-for="item in infrabooks"
        :key="item.uuid || item.id || item.name"
      >
        <div class="book-card rounded-3 overflow-hidden h-100 d-flex flex-column">
          <div class="poster-wrapper position-relative">
            <img
              v-if="item.poster_path && !failedImages[item.uuid || item.poster_path]"
              :src="`${baseUrl}/static/images/infra/${item.poster_path}`"
              class="poster-img w-100 h-100"
              :alt="item.name || 'Book poster'"
              @error="onImageError(item)"
            />
            <div
              v-else
              class="poster-fallback w-100 h-100 d-flex align-items-center justify-content-center"
            >
              <font-awesome-icon :icon="['fas', 'book-open']" class="fa-2x opacity-50" />
            </div>
            <span class="badge type-badge position-absolute top-0 end-0 m-2">
              {{ formatBookType(item.book_type || activeTab) }}
            </span>
          </div>

          <div class="p-3 d-flex flex-column flex-grow-1">
            <h6 class="book-title text-light fw-semibold mb-3" :title="item.name">
              {{ item.name }}
            </h6>

            <div class="d-flex gap-2 mt-auto pt-2 border-top border-secondary border-opacity-25">
              <button
                type="button"
                class="btn btn-sm btn-action-edit flex-fill d-inline-flex align-items-center justify-content-center gap-2"
                @click="goToForm(item.uuid)"
              >
                <font-awesome-icon :icon="['fas', 'pencil']" />
                <span>Update</span>
              </button>
              <button
                type="button"
                class="btn btn-sm btn-action-delete flex-fill d-inline-flex align-items-center justify-content-center gap-2"
                @click="apiDelete(item.uuid)"
              >
                <font-awesome-icon :icon="['fas', 'trash']" />
                <span>Delete</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Manage Access Modal (Infra Book only) -->
    <div
      v-if="showAccessModal && activeTab === 'infra_book' && canManageAccess"
      class="access-modal-backdrop d-flex align-items-center justify-content-center p-3"
      @click.self="showAccessModal = false"
    >
      <div class="access-modal rounded-3 shadow-lg w-100">
        <div
          class="d-flex align-items-center justify-content-between p-3 border-bottom border-secondary border-opacity-25"
        >
          <div class="d-flex align-items-center gap-2">
            <font-awesome-icon :icon="['fas', 'people-group']" class="text-primary" />
            <h6 class="mb-0 text-light fw-semibold">Infra Book Allowed Groups</h6>
          </div>
          <button
            type="button"
            class="btn btn-sm btn-outline-secondary border-0 text-light"
            @click="showAccessModal = false"
          >
            <font-awesome-icon :icon="['fas', 'xmark']" />
          </button>
        </div>

        <div class="p-3">
          <div class="input-group input-group-sm mb-3">
            <span class="input-group-text search-addon border-end-0">
              <font-awesome-icon :icon="['fas', 'magnifying-glass']" />
            </span>
            <input
              type="text"
              class="form-control search-input border-start-0"
              placeholder="Filter groups..."
              v-model="groupSearch"
            />
          </div>

          <div v-if="digioRoles.length === 0" class="text-center text-secondary py-4 small">
            Loading groups...
          </div>
          <div v-else-if="filteredRoles.length === 0" class="text-center text-secondary py-4 small">
            No matching groups found.
          </div>
          <div v-else class="access-group-list row g-2">
            <div class="col-12 col-sm-6" v-for="role in filteredRoles" :key="role">
              <label
                class="group-check-card d-flex align-items-center justify-content-between gap-2 p-2 rounded-2 w-100"
                :class="{
                  'group-check-card--active': isGroupAssigned(role),
                  'opacity-75': togglingGroup === role,
                }"
              >
                <div class="d-flex align-items-center gap-2 overflow-hidden">
                  <input
                    type="checkbox"
                    class="form-check-input m-0 flex-shrink-0"
                    :checked="isGroupAssigned(role)"
                    :disabled="Boolean(togglingGroup)"
                    @change="onToggleGroup(role, $event.target.checked)"
                  />
                  <span class="text-light small text-truncate" :title="role">{{ role }}</span>
                </div>
                <span
                  v-if="togglingGroup === role"
                  class="spinner-border spinner-border-sm text-primary flex-shrink-0"
                  role="status"
                ></span>
              </label>
            </div>
          </div>
        </div>

        <div
          class="d-flex align-items-center justify-content-between px-3 py-2 border-top border-secondary border-opacity-25"
        >
          <span class="small text-secondary">{{ allowedGroups.length }} group(s) assigned</span>
          <button type="button" class="btn btn-sm btn-secondary" @click="showAccessModal = false">
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'

export default {
  name: 'InfrabooksComponents',
  components: { FontAwesomeIcon },
  props: {
    infrabooks: {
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
    activeTab: {
      type: String,
      default: 'work_book',
    },
    isForbidden: {
      type: Boolean,
      default: false,
    },
    canManageAccess: {
      type: Boolean,
      default: false,
    },
    allowedGroups: {
      type: Array,
      default: () => [],
    },
    digioRoles: {
      type: Array,
      default: () => [],
    },
    togglingGroup: {
      type: String,
      default: null,
    },
  },
  emits: ['changeTab', 'toggleGroupAccess', 'searchData', 'goTo', 'apiDelete'],
  data() {
    return {
      searchValue: '',
      baseUrl: baseUrl,
      failedImages: {},
      showAccessModal: false,
      groupSearch: '',
    }
  },
  computed: {
    filteredRoles() {
      const q = this.groupSearch.trim().toLowerCase()
      if (!q) return this.digioRoles
      return this.digioRoles.filter((role) => role.toLowerCase().includes(q))
    },
  },
  watch: {
    activeTab(val) {
      this.searchValue = ''
      if (val !== 'infra_book') {
        this.showAccessModal = false
      }
    },
  },
  methods: {
    openAccessModal() {
      this.groupSearch = ''
      this.showAccessModal = true
    },
    isGroupAssigned(role) {
      const target = String(role || '')
        .trim()
        .toLowerCase()
      return this.allowedGroups.some(
        (g) =>
          String(g?.group_name || '')
            .trim()
            .toLowerCase() === target,
      )
    },
    onToggleGroup(role, checked) {
      this.$emit('toggleGroupAccess', { role, checked })
    },
    selectTab(tab) {
      if (tab !== this.activeTab) {
        this.$emit('changeTab', tab)
      }
    },
    searchData(value) {
      const inputVal = document.getElementById('search-value')?.value ?? value
      this.searchValue = inputVal
      this.$emit('searchData', inputVal)
    },
    goToForm(uuid) {
      this.$emit('goTo', uuid)
    },
    apiDelete(uuid) {
      this.$emit('apiDelete', uuid)
    },
    onImageError(item) {
      const key = item.uuid || item.poster_path
      if (key) {
        this.failedImages = { ...this.failedImages, [key]: true }
      }
    },
    formatBookType(type) {
      return type === 'infra_book' ? 'Infra Book' : 'Work Book'
    },
  },
}
</script>

<style scoped>
.tab-switcher {
  background-color: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.tab-btn {
  border: none;
  transition: all 0.2s ease;
}

.tab-btn--active {
  background-color: #0d6efd;
  color: #fff;
  box-shadow: 0 2px 8px rgba(13, 110, 253, 0.35);
}

.tab-btn--inactive {
  background-color: transparent;
  color: rgba(255, 255, 255, 0.65);
}

.tab-btn--inactive:hover {
  color: #fff;
  background-color: rgba(255, 255, 255, 0.06);
}

.search-box {
  min-width: 240px;
  max-width: 340px;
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

.book-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.book-card:hover {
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

.book-card:hover .poster-img {
  transform: scale(1.03);
}

.poster-fallback {
  color: rgba(255, 255, 255, 0.35);
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0.01));
}

.type-badge {
  background-color: rgba(15, 23, 42, 0.78);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #e2e8f0;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.02em;
}

.book-title {
  display: -webkit-box;
  line-clamp: 2;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 2.5rem;
  line-height: 1.25rem;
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

.state-icon--warn {
  background-color: rgba(251, 191, 36, 0.12);
  color: #fbbf24;
}

.btn-manage-access {
  background-color: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #e2e8f0;
  transition: all 0.15s ease;
}

.btn-manage-access:hover {
  background-color: rgba(255, 255, 255, 0.14);
  border-color: rgba(255, 255, 255, 0.28);
  color: #fff;
}

.access-modal-backdrop {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.68);
  backdrop-filter: blur(4px);
  z-index: 1050;
}

.access-modal {
  max-width: 580px;
  background-color: #1e2229;
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.access-group-list {
  max-height: 320px;
  overflow-y: auto;
}

.group-check-card {
  cursor: pointer;
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.15s ease;
}

.group-check-card:hover {
  background-color: rgba(255, 255, 255, 0.08);
}

.group-check-card--active {
  background-color: rgba(13, 110, 253, 0.14);
  border-color: rgba(13, 110, 253, 0.45);
}
</style>
