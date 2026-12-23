<template>
  <div class="pill-container" role="tablist">
    <button
      type="button"
      role="tab"
      class="pill-btn btn btn-sm px-3 py-2 rounded-2 fw-semibold"
      :class="active === 'all' ? 'pill-btn--active' : 'pill-btn--inactive'"
      :aria-selected="active === 'all'"
      @click="changeActive(true, {})"
    >
      All
    </button>
    <button
      type="button"
      role="tab"
      class="pill-btn btn btn-sm px-3 py-2 rounded-2 fw-semibold"
      :class="active === item.name ? 'pill-btn--active' : 'pill-btn--inactive'"
      :aria-selected="active === item.name"
      v-for="item in pCategories"
      :key="item.uid || item.id || item.name"
      @click="changeActive(false, item)"
    >
      {{ item.name }}
    </button>
  </div>
</template>

<script>
export default {
  name: 'PillsProductsComponent',
  props: ['pCategories'],
  emits: ['filterVideoFeed'],
  data() {
    return {
      active: 'all',
    }
  },
  methods: {
    changeActive(isAll, item) {
      this.active = isAll ? 'all' : item.name
      this.$emit('filterVideoFeed', item.uid === undefined ? 'all' : item.uid)
    },
  },
}
</script>

<style scoped>
.pill-container {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  overflow-x: auto;
  padding: 4px;
  background-color: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 0.5rem;
  max-width: 100%;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}

.pill-container::-webkit-scrollbar {
  display: none;
}

.pill-btn {
  flex-shrink: 0;
  border: none;
  white-space: nowrap;
  transition: all 0.2s ease;
}

.pill-btn--active {
  background-color: #0d6efd;
  color: #fff;
  box-shadow: 0 2px 8px rgba(13, 110, 253, 0.35);
}

.pill-btn--inactive {
  background-color: transparent;
  color: rgba(255, 255, 255, 0.65);
}

.pill-btn--inactive:hover {
  color: #fff;
  background-color: rgba(255, 255, 255, 0.08);
}
</style>
