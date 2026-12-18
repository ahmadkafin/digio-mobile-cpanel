<template>
  <div
    class="nav flex-row flex-md-column nav-pills custom-nav-btn p-1 rounded-3 gap-1"
    id="v-pills-tab"
    role="tablist"
    aria-orientation="vertical"
  >
    <button
      class="nav-link active d-inline-flex align-items-center gap-2 px-3 py-2 rounded-2 fw-semibold"
      id="v-pills-home-tab"
      data-bs-toggle="pill"
      data-bs-target="#v-pills-home"
      type="button"
      role="tab"
      aria-controls="v-pills-home"
      aria-selected="true"
      @click="loadHome"
    >
      <font-awesome-icon :icon="['fas', 'house']" />
      <span>Home</span>
    </button>
    <button
      class="nav-link d-inline-flex align-items-center gap-2 px-3 py-2 rounded-2 fw-semibold"
      id="v-pills-profile-tab"
      data-bs-toggle="pill"
      data-bs-target="#v-pills-profile"
      type="button"
      role="tab"
      aria-controls="v-pills-profile"
      aria-selected="false"
      @click="loadProfile"
    >
      <font-awesome-icon :icon="['fas', 'grip']" />
      <span>Apps</span>
    </button>
  </div>
</template>

<script>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'

export default {
  name: 'SideMenuComponents',
  components: { FontAwesomeIcon },
  methods: {
    loadHome() {
      this.$emit('callHome')
    },
    loadProfile() {
      this.$emit('callProfile')
    },
  },
}
</script>

<style scoped>
.custom-nav-btn {
  background-color: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  min-width: 150px;
}

.custom-nav-btn > .nav-link {
  color: rgba(255, 255, 255, 0.7);
  transition: all 0.18s ease;
  text-align: left;
}

.custom-nav-btn > .nav-link:hover:not(.active) {
  color: #fff;
  background-color: rgba(255, 255, 255, 0.06);
}

.custom-nav-btn > .nav-link.active {
  background-color: #0d6efd;
  color: #fff;
  box-shadow: 0 2px 10px rgba(13, 110, 253, 0.35);
}
</style>
