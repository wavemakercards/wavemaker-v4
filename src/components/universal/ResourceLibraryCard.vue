<template>
  <article class="resource-card">
    <button
      class="resource-card-open"
      :aria-label="item.title || this.$root.setlang.tools.name"
      :title="item.title || this.$root.setlang.tools.name"
      @click="$emit('open', item)"
    >
      <span class="resource-card-cover">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path :d="iconPath" />
        </svg>
        <span class="resource-card-cover-title">
          {{ item.title || this.$root.setlang.tools.name }}
        </span>
      </span>
      <span class="resource-card-details">
        <span class="resource-card-title">
          {{ item.title || this.$root.setlang.tools.name }}
        </span>
        <span v-if="item.description" class="resource-card-description">
          {{ item.description }}
        </span>
        <span class="resource-card-updated">
          {{ $root.niceDate(item.lastupdated) }}
        </span>
      </span>
    </button>
    <button
      v-if="showDelete"
      class="resource-card-delete"
      :aria-label="this.$root.setlang.confirmmodal.confirmdelete + ' ' + (item.title || '')"
      :title="this.$root.setlang.confirmmodal.confirmdelete + ' ' + (item.title || '')"
      @click.stop="$emit('delete', item)"
    >
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M19,4H15.5L14.5,3H9.5L8.5,4H5V6H19M6,19A2,2 0 0,0 8,21H16A2,2 0 0,0 18,19V7H6V19Z" />
      </svg>
    </button>
  </article>
</template>

<script>
const iconPaths = {
  planningboard:
    "M22,9V7H20V5A2,2 0 0,0 18,3H4A2,2 0 0,0 2,5V19A2,2 0 0,0 4,21H18A2,2 0 0,0 20,19V17H22V15H20V13H22V11H20V9H22M18,19H4V5H18V19M6,13H11V17H6V13M12,7H16V10H12V7M6,7H11V12H6V7M12,11H16V17H12V11Z",
  mindmap:
    "M21 16V13C21 11.89 20.11 11 19 11H13V8H15V2H9V8H11V11H5C3.89 11 3 11.89 3 13V16H1V22H7V16H5V13H11V16H9V22H15V16H13V13H19V16H17V22H23V16H21M11 4H13V6H11V4M5 20H3V18H5V20M13 20H11V18H13V20M21 20H19V18H21V20Z",
  snowflake:
    "M14.25,12L16.27,11H23L22,9H18.03L20.42,5.83L19.43,3.83L15.37,9.2L13.35,10.21L13.75,8L17.83,2.62L15.64,2.22L12,7L8.4,2.2L6.2,2.6L10.26,8L10.66,10.21L8.82,9.29L8.66,9.21L4.6,3.8L3.6,5.8L6,9H2L1,11H7.77L9.75,12L7.73,13H1L2,15H5.97L3.58,18.17L4.57,20.17L8.63,14.8L10.65,13.79L10.25,16L6.17,21.38L8.36,21.79L12,17L15.6,21.8L17.8,21.4L13.74,16L13.34,13.79L15.34,14.79L19.4,20.2L20.4,18.2L18,15H22L23,13H16.23",
  timeline:
    "M12,20A7,7 0 0,1 5,13A7,7 0 0,1 12,6A7,7 0 0,1 19,13A7,7 0 0,1 12,20M12,4A9,9 0 0,0 3,13A9,9 0 0,0 12,22A9,9 0 0,0 21,13A9,9 0 0,0 12,4M12.5,8H11V14L15.75,16.85L16.5,15.62L12.5,13.25V8M7.88,3.39L6.6,1.86L2,5.71L3.29,7.24L7.88,3.39M22,5.72L17.4,1.86L16.11,3.39L20.71,7.25L22,5.72Z",
  gridplanner:
    "M10,4V8H14V4H10M16,4V8H20V4H16M16,10V14H20V10H16M16,16V20H20V16H16M14,20V16H10V20H14M8,20V16H4V20H8M8,14V10H4V14H8M8,8V4H4V8H8M10,14H14V10H10V14M4,2H20A2,2 0 0,1 22,4V20A2,2 0 0,1 20,22H4C2.92,22 2,21.1 2,20V4A2,2 0 0,1 4,2Z",
};

export default {
  name: "ResourceLibraryCard",
  emits: ["open", "delete"],
  props: {
    item: {
      type: Object,
      required: true,
    },
    icon: {
      type: String,
      required: true,
      validator: (value) => Object.prototype.hasOwnProperty.call(iconPaths, value),
    },
    showDelete: {
      type: Boolean,
      default: true,
    },
  },
  computed: {
    iconPath() {
      return iconPaths[this.icon];
    },
  },
};
</script>

<style scoped>
.resource-card {
  position: relative;
  min-width: 0;
}

.resource-card-open {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: auto;
  padding: 0;
  border: 0;
  background: transparent;
  color: var(--window-f);
  text-align: left;
}

.resource-card-cover {
  display: flex;
  width: 100%;
  aspect-ratio: 2 / 3;
  flex-direction: column;
  justify-content: space-between;
  padding: var(--space-4);
  border: 1px solid var(--c5);
  border-left: 4px solid var(--primary);
  border-radius: 2px var(--radius-md) var(--radius-md) 2px;
  background: linear-gradient(145deg, var(--c7), var(--c10));
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.26);
  color: var(--c10-f);
  transition: transform var(--motion-fast), box-shadow var(--motion-fast);
}

.resource-card-cover svg {
  width: 36px;
  height: 36px;
  fill: var(--primary);
}

.resource-card-cover-title {
  display: -webkit-box;
  overflow: hidden;
  color: var(--c10-f);
  font-family: var(--pagefont);
  font-size: 1.2rem;
  font-weight: 700;
  line-height: 1.25;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

.resource-card-open:hover .resource-card-cover,
.resource-card-open:focus-visible .resource-card-cover {
  transform: translateY(-4px);
  box-shadow: 0 18px 34px rgba(0, 0, 0, 0.34);
}

.resource-card-details {
  display: grid;
  gap: var(--space-1);
  padding: var(--space-3) var(--space-1) 0;
}

.resource-card-title {
  overflow: hidden;
  font-family: var(--pagefont);
  font-size: 1rem;
  font-weight: 700;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.resource-card-description,
.resource-card-updated {
  overflow: hidden;
  color: var(--c3);
  font-size: 0.8rem;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.resource-card-delete {
  position: absolute;
  top: var(--space-2);
  right: var(--space-2);
  display: grid;
  width: 36px;
  height: 36px;
  place-items: center;
  padding: 0;
  border: 1px solid var(--c5);
  border-radius: var(--radius-sm);
  background: var(--c9);
  color: var(--c10-f);
  cursor: pointer;
  opacity: 0.9;
  transition: background-color var(--motion-fast), color var(--motion-fast);
}

.resource-card-delete svg {
  width: 18px;
  height: 18px;
  fill: currentColor;
}

.resource-card-delete:hover,
.resource-card-delete:focus-visible {
  border-color: var(--danger);
  background: var(--danger);
  color: var(--danger-f);
}
</style>
