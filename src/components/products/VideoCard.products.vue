<template>
  <div class="video-card rounded-3 overflow-hidden h-100 d-flex flex-column">
    <div class="poster-wrapper position-relative">
      <img
        v-if="video.video_thumbnail_path && !failedImage"
        :src="`${baseUrl}/${video.video_thumbnail_path}`"
        class="poster-img w-100 h-100"
        :alt="video.video_name || 'Video thumbnail'"
        @error="onImageError"
      />
      <div
        v-else
        class="poster-fallback w-100 h-100 d-flex align-items-center justify-content-center"
      >
        <font-awesome-icon :icon="['fas', 'video']" class="fa-2x opacity-50" />
      </div>
      <span
        class="badge position-absolute top-0 end-0 m-2"
        :class="video.isEnable ? 'status-badge--active' : 'status-badge--inactive'"
      >
        {{ video.isEnable ? 'Enabled' : 'Disabled' }}
      </span>
    </div>

    <div class="p-3 d-flex flex-column flex-grow-1">
      <h6 class="video-title text-light fw-semibold mb-2" :title="video.video_name">
        {{ video.video_name }}
      </h6>
      <p class="video-desc small clamp-3 mb-3">
        {{ video.video_description || '-' }}
      </p>

      <div class="d-flex gap-2 mt-auto pt-2 border-top border-secondary border-opacity-25">
        <button
          type="button"
          class="btn btn-sm btn-action-view d-inline-flex align-items-center justify-content-center px-2"
          title="View"
          @click="handleView"
        >
          <font-awesome-icon :icon="['fas', 'eye']" />
        </button>
        <button
          type="button"
          class="btn btn-sm btn-action-edit flex-fill d-inline-flex align-items-center justify-content-center gap-1"
          title="Edit"
          @click="handleUpdate"
        >
          <font-awesome-icon :icon="['fas', 'pencil']" />
          <span>Edit</span>
        </button>
        <button
          type="button"
          class="btn btn-sm flex-fill d-inline-flex align-items-center justify-content-center gap-1"
          :class="video.isEnable ? 'btn-action-deactivate' : 'btn-action-activate'"
          :title="video.isEnable ? 'Disable' : 'Enable'"
          @click="handleToggleEnable"
        >
          <font-awesome-icon :icon="['fas', video.isEnable ? 'eye-slash' : 'check']" />
          <span>{{ video.isEnable ? 'Disable' : 'Enable' }}</span>
        </button>
        <button
          type="button"
          class="btn btn-sm btn-action-delete d-inline-flex align-items-center justify-content-center px-2"
          title="Delete"
          @click="handleDelete"
        >
          <font-awesome-icon :icon="['fas', 'trash']" />
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { BASE_API_URL as baseUrl } from '@/utils/baseUrl.utils'

export default {
  name: 'VideoCardProducts',
  components: { FontAwesomeIcon },
  props: {
    video: {
      type: Object,
      required: true,
    },
  },
  emits: ['viewVideo', 'deleteVideo', 'switchEnable'],
  data() {
    return {
      baseUrl,
      failedImage: false,
    }
  },
  watch: {
    'video.video_thumbnail_path'() {
      this.failedImage = false
    },
  },
  methods: {
    onImageError() {
      this.failedImage = true
    },
    handleView() {
      this.$emit('viewVideo', this.video)
    },
    handleUpdate() {
      this.$router.push({
        name: 'video-detail',
        params: {
          path: this.video.id,
        },
        state: {
          payload: JSON.parse(JSON.stringify(this.video)),
        },
      })
    },
    handleDelete() {
      this.$emit('deleteVideo', this.video.id)
    },
    handleToggleEnable() {
      this.$emit('switchEnable', { id: this.video.id, status: !this.video.isEnable })
    },
  },
}
</script>

<style scoped>
.video-card {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.09);
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.video-card:hover {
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

.video-card:hover .poster-img {
  transform: scale(1.03);
}

.poster-fallback {
  color: rgba(255, 255, 255, 0.35);
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0.01));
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

.video-title {
  display: -webkit-box;
  line-clamp: 2;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 2.5rem;
  line-height: 1.25rem;
}

.video-desc {
  color: rgba(255, 255, 255, 0.65);
  line-height: 1.45;
  min-height: 4.35em;
}

.clamp-3 {
  display: -webkit-box;
  line-clamp: 3;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.btn-action-view {
  color: #60a5fa;
  background-color: rgba(96, 165, 250, 0.1);
  border: 1px solid rgba(96, 165, 250, 0.25);
  transition: all 0.15s ease;
}

.btn-action-view:hover {
  background-color: rgba(96, 165, 250, 0.2);
  border-color: rgba(96, 165, 250, 0.45);
  color: #bfdbfe;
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
</style>
