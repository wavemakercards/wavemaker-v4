<template>
  <div id="ToolHome" class="resource-library-page" v-if="!$root.$data.session.snowflake.selected">
    <div class="wavemaker_info_box">
      <header class="resource-library-header">
        <h1>{{ this.$root.setlang.tools.snowflake }}</h1>
        <button
          @click="showaddform = !showaddform"
          class="interfaceBtn resource-library-add"
          :aria-label="showaddform ? this.$root.setlang.cards.close : this.$root.setlang.cards.createnewbtn"
          :aria-expanded="showaddform"
          :title="showaddform ? this.$root.setlang.cards.close : this.$root.setlang.cards.createnewbtn"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M17,13H13V17H11V13H7V11H11V7H13V11H17M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
          </svg>
          {{ showaddform ? this.$root.setlang.cards.close : this.$root.setlang.cards.createnewbtn }}
        </button>
      </header>

      <div v-if="showaddform">
        <hr />
        <input type="text" v-model="title" :placeholder="this.$root.setlang.tools.name" class="formInput" />
        <!--
       <input type="text" v-model="description" :placeholder="this.$root.setlang.tools.description"
          class="formInput" />
        -->

        <div style="text-align: right">
          <button
            @click="addItem"
            class="interfaceBtn"
            :aria-label="this.$root.setlang.cards.createnewbtn"
            :title="this.$root.setlang.cards.createnewbtn"
          >
            <svg viewBox="0 0 24 24">
              <path
                d="M17,13H13V17H11V13H7V11H11V7H13V11H17M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
            </svg>
          </button>
        </div>
      </div>
      <hr />

      <div v-if="!showaddform" class="resource-library-grid">
        <ResourceLibraryCard
          v-for="item in Snowflakes"
          :key="item.uuid"
          :item="item"
          icon="snowflake"
          @open="chooseItem"
          @delete="deleteItem"
        />
        <button v-if="!Snowflakes || !Snowflakes.length" class="resource-library-empty" @click="showaddform = true">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M17,13H13V17H11V13H7V11H11V7H13V11H17M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
          </svg>
          {{ this.$root.setlang.cards.createnewbtn }}
        </button>
      </div>
    </div>
  </div>

  <SnowFlakeTool v-if="$root.$data.session.snowflake.selected" />
</template>

<script>
import SnowFlakeTool from "./SnowFlakeTool.vue"
import ResourceLibraryCard from "@/components/universal/ResourceLibraryCard.vue";
export default {
  name: "PlanningBoardHome",
  components: {
    SnowFlakeTool,
    ResourceLibraryCard
  },
  data() {
    return {
      title: null,
      description: null,
      showaddform: false,
      Snowflakes: this.$root.useObservable(this.$root.liveQuery(async () => await this.$root.db.Snowflake.toArray())),
    };
  },
  methods: {
    deleteItem(item) {


      this.$swal(
        {
          title: 'Are you sure?',
          text: "You won't be able to undo this!",
          icon: 'question',
          showCancelButton: true,
          confirmButtonColor: '#3085d6',
          cancelButtonColor: '#d33',
          confirmButtonText: 'Yes, delete it!'
        }).then((result) => {
          if (result.isConfirmed) {

            this.$root.DeleteRecord("Snowflake", item.uuid)

            this.$swal(
              'Deleted!',
              'Your file has been deleted.',
              'success'
            )
          }
        }
        )

    },
    chooseItem(item) {
      this.$root.session.snowflake.selected = this.$root.useObservable(this.$root.liveQuery(async () => await this.$root.db.Snowflake.get(item.uuid)))
    },
    addItem() {
      if (!this.title) {
        alert(this.$root.setlang.tools.warn);
        return false;
      }
      let obj = {};
      obj.title = this.title;
      obj.description = this.description;
      obj.content = [];
      obj.uuid = this.$root.uuid(); // genertate your own UUID so thta you can update the shadow db
      this.$root.AddRecord("Snowflake", obj);
      this.title = "";
      this.description = "";
      this.showaddform = false;
    },
  },
  created() {
    if (!this.$root.$data.session.snowflake) {
      this.$root.$data.session.snowflake = {};
    }
  },
};
</script>

<style scoped>
.title {
  font-size: 1.5em;
  font-weight: bold;
}

td {
  padding: 10px;
}
</style>
