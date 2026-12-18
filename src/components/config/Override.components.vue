<template>
  <div class="override-wrapper">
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
            placeholder="Search overrides..."
            id="search-value"
            v-model="searchQuery"
          />
        </div>
      </div>
    </div>

    <!-- Loading State -->
    <div v-if="isLoading" class="dark-table-wrapper rounded-3 p-3">
      <div class="placeholder-glow d-flex flex-column gap-2">
        <span class="placeholder col-12 rounded py-3" style="opacity: 0.16" v-for="n in 4" :key="n"></span>
      </div>
    </div>

    <!-- Empty State -->
    <div
      v-else-if="noData || filteredOverride.length === 0"
      class="state-panel text-center py-5 px-3 rounded-3"
    >
      <div class="state-icon mx-auto mb-3">
        <font-awesome-icon :icon="['fas', 'table']" />
      </div>
      <h6 class="text-light fw-semibold mb-1">
        {{ noData ? 'No Data' : 'No Overrides Found' }}
      </h6>
      <p class="text-secondary small mb-0">
        {{ noData ? 'There are no menu overrides configured yet.' : 'Try adjusting your search query.' }}
      </p>
    </div>

    <!-- Dark Table -->
    <div v-else class="dark-table-wrapper rounded-3 overflow-hidden">
      <div class="table-responsive">
        <table class="table table-dark table-hover align-middle mb-0 custom-dark-table">
          <thead>
            <tr>
              <th scope="col" class="text-center" style="width: 56px">#</th>
              <th scope="col">Name / Type</th>
              <th scope="col">URL</th>
              <th scope="col">Path 1</th>
              <th scope="col">Path 2</th>
              <th scope="col" class="text-center">Based on Type?</th>
              <th scope="col" class="text-center" style="width: 110px">Action</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in filteredOverride" :key="item.uuid || index">
              <td class="text-center text-secondary small">{{ index + 1 }}</td>
              <td class="fw-semibold text-light">
                {{ item.name === null ? item.contenttype : item.name }}
              </td>
              <td>
                <span v-if="item.url === '#'" class="badge standalone-badge">Standalone</span>
                <span v-else class="text-secondary small text-break">{{ item.url || '-' }}</span>
              </td>
              <td class="font-monospace small text-light opacity-75">
                {{ item.x !== null ? item.x : '-' }}
              </td>
              <td class="font-monospace small text-light opacity-75">
                {{ item.y !== null ? item.y : '-' }}
              </td>
              <td class="text-center">
                <font-awesome-icon
                  v-if="item.y === '@contentstring'"
                  :icon="['fas', 'check-circle']"
                  class="text-success fs-5"
                />
                <font-awesome-icon
                  v-else
                  :icon="['fas', 'xmark-circle']"
                  class="text-danger fs-5"
                />
              </td>
              <td class="text-center">
                <button
                  type="button"
                  class="btn btn-sm btn-action-delete d-inline-flex align-items-center gap-1"
                  @click="deleteOverride(item.uuid)"
                >
                  <font-awesome-icon :icon="['fas', 'trash']" />
                  <span>Delete</span>
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import apiServices from '@/services/api.services'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'

export default {
  name: 'OverrideComponents',
  props: {
    override: {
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
  components: { FontAwesomeIcon },
  data() {
    return {
      searchQuery: '',
    }
  },
  computed: {
    filteredOverride() {
      const q = this.searchQuery.trim().toLowerCase()
      if (!q) return this.override
      return this.override.filter((item) => {
        const label = String(item.name === null ? item.contenttype : item.name || '').toLowerCase()
        const url = String(item.url === '#' ? 'standalone' : item.url || '').toLowerCase()
        const x = String(item.x || '').toLowerCase()
        const y = String(item.y || '').toLowerCase()
        return label.includes(q) || url.includes(q) || x.includes(q) || y.includes(q)
      })
    },
  },
  methods: {
    async deleteOverride(uuid) {
      await apiServices
        .deleteOverride({ uuid: uuid })
        .then(() => {
          this.$emit('fetchOverride')
          this.$toast.success('204 - Successfully delete override menu')
        })
        .catch(() => {
          this.$toast.error('Error')
        })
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

.dark-table-wrapper {
  background-color: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.custom-dark-table {
  --bs-table-bg: transparent;
  --bs-table-hover-bg: rgba(255, 255, 255, 0.05);
  --bs-table-border-color: rgba(255, 255, 255, 0.08);
}

.custom-dark-table thead th {
  background-color: rgba(255, 255, 255, 0.05);
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  padding: 0.85rem 0.75rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.custom-dark-table tbody td {
  padding: 0.8rem 0.75rem;
}

.standalone-badge {
  background-color: rgba(13, 110, 253, 0.18);
  border: 1px solid rgba(13, 110, 253, 0.4);
  color: #93c5fd;
  font-weight: 600;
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
