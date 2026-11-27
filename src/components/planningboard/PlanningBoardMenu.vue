<template>
  <div id="ToolHome" class="resource-library-page" v-if="!$root.session.writer.selected">
    <div class="wavemaker_info_box">
      <header class="resource-library-header">
        <h1>{{ this.$root.setlang.tools.planningboard }}</h1>
        <button
          @click="addItem"
          class="interfaceBtn resource-library-add"
          :aria-label="this.$root.setlang.cards.createnewbtn"
          :title="this.$root.setlang.cards.createnewbtn"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M17,13H13V17H11V13H7V11H11V7H13V11H17M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
          </svg>
          {{ this.$root.setlang.cards.createnewbtn }}
        </button>
      </header>

      <hr />

      <div class="resource-library-grid">
        <ResourceLibraryCard
          v-for="item in toollist"
          :key="item.uuid"
          :item="item"
          icon="planningboard"
          :show-delete="false"
          @open="setLiveQuery"
        />
        <button v-if="!toollist || !toollist.length" class="resource-library-empty" @click="addItem">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M17,13H13V17H11V13H7V11H11V7H13V11H17M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
          </svg>
          {{ this.$root.setlang.cards.createnewbtn }}
        </button>
      </div>
    </div>
  </div>

  <PlanningBoard v-if="$root.session.writer.selected" :key="$root.session.writer.selected.lastupdated" />
</template>

<script>

import PlanningBoard from "./PlanningBoard.vue";
import ResourceLibraryCard from "@/components/universal/ResourceLibraryCard.vue";
export default {
  name: "PlanningBoardHome",
  components: {
    PlanningBoard,
    ResourceLibraryCard,
  },
  data() {
    return {
      toollist: this.$root.useObservable(this.$root.liveQuery(async () => await this.$root.db.Writer.toArray())),
    };
  },
  methods: {
    addItem() {
      let obj = {};
      obj.title = '';
      obj.description = '';
      obj.files = [];
      obj.uuid = this.$root.uuid(); // genertate your own UUID so thta you can update the   db
      this.$root.AddRecord("Writer", obj);
      this.$root.session.writer.selected = obj
    },
    setLiveQuery(item) {
      this.$root.session.writer.selected = this.$root.useObservable(this.$root.liveQuery(() => this.$root.db.Writer.get(item.uuid)))
    }
  },
  created() {
    if (!this.$root.session.writer) {
      this.$root.session.writer = {};
    }
  },
};
</script>

<style scoped>
#ToolHome {
  position: absolute;
  top: 0px;
  bottom: 0px;
  left: auto;
  width: 100%;
  margin: 0 auto;
  overflow-y: auto;
}

.title {
  font-size: 1.5em;
  font-weight: bold;
}

td {
  padding: 10px;
}
</style>
