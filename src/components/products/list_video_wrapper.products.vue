<template>
  <!-- Loading Skeletons -->
  <div class="row g-3" v-if="isLoading">
    <div class="col-12 col-sm-6 col-lg-4" v-for="n in 3" :key="'skeleton-' + n">
      <div class="video-card rounded-3 overflow-hidden h-100" aria-hidden="true">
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
            <span class="placeholder col-2 rounded py-3"></span>
            <span class="placeholder col-4 rounded py-3"></span>
            <span class="placeholder col-4 rounded py-3"></span>
            <span class="placeholder col-2 rounded py-3"></span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Empty State -->
  <div v-else-if="!vData?.docs?.length" class="state-panel text-center py-5 px-3 rounded-3">
    <div class="state-icon mx-auto mb-3">
      <font-awesome-icon :icon="['fas', 'video']" />
    </div>
    <h6 class="text-light fw-semibold mb-1">No Videos Found</h6>
    <p class="text-secondary small mb-0">
      There are no videos matching your current filter or search query.
    </p>
  </div>

  <!-- Video Cards Grid -->
  <template v-else>
    <div class="row g-3">
      <div
        class="col-12 col-sm-6 col-lg-4"
        v-for="item in vData.docs"
        :key="item.id || item.uid || item"
      >
        <VideoCardProducts
          :video="item"
          @viewVideo="handleView($event)"
          @deleteVideo="handleDelete($event)"
          @switchEnable="handleToggleEnable($event)"
        />
      </div>
    </div>

    <!-- Pagination -->
    <div class="d-flex justify-content-center mt-4" v-if="vData.pages >= 1">
      <nav aria-label="Video Pagination">
        <ul class="pagination pagination-sm dark-pagination mb-0 gap-1">
          <li class="page-item" :class="{ disabled: currentPage <= 1 }">
            <button class="page-link rounded-2" @click="changePage(currentPage - 1)">
              Previous
            </button>
          </li>
          <li
            class="page-item"
            v-for="page in vData.pages"
            :key="page"
            :class="{ active: currentPage === page }"
          >
            <button class="page-link rounded-2" @click="changePage(page)">{{ page }}</button>
          </li>
          <li class="page-item" :class="{ disabled: currentPage >= vData.pages }">
            <button class="page-link rounded-2" @click="changePage(currentPage + 1)">Next</button>
          </li>
        </ul>
      </nav>
    </div>
  </template>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import VideoCardProducts from './VideoCard.products.vue'

export default {
  name: 'ListVideoWrapperProducts',
  components: { FontAwesomeIcon, VideoCardProducts },
  props: {
    vData: {
      type: Object,
      default: () => ({ docs: [], pages: 0, total: 0 }),
    },
    currentPage: {
      type: Number,
      default: 1,
    },
    isLoading: {
      type: Boolean,
      default: false,
    },
  },
  emits: ['changePage', 'viewVideo', 'deleteVideo', 'switchEnable'],
  methods: {
    changePage(page) {
      if (page >= 1 && page <= this.vData.pages && page !== this.currentPage) {
        this.$emit('changePage', page)
      }
    },
    handleView(video) {
      this.$emit('viewVideo', video)
    },
    handleDelete(id) {
      this.$emit('deleteVideo', id)
    },
    handleToggleEnable(param) {
      this.$emit('switchEnable', param)
    },
  },
}
</script>

<style scoped>
.video-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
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
