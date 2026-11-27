<template>
  <div id="ToolHome" v-if="!$root.session.writer.selected">
    <div class="wavemaker_info_box">
      <table style="width: 100%">
        <tbody>
          <tr>
            <td>
              <h1>{{ this.$root.setlang.tools.writer }}</h1>
            </td>
            <td>
              <button
                @click="addItem"
                class="interfaceBtn"
                :aria-label="this.$root.setlang.writer.newfile"
                :title="this.$root.setlang.writer.newfile"
              >
                <svg viewBox="0 0 24 24">
                  <path
                    d="M13 19C13 20.1 13.3 21.12 13.81 22H6C4.89 22 4 21.11 4 20V4C4 2.9 4.89 2 6 2H7V9L9.5 7.5L12 9V2H18C19.1 2 20 2.89 20 4V13.09C19.67 13.04 19.34 13 19 13C15.69 13 13 15.69 13 19M20 18V15H18V18H15V20H18V23H20V20H23V18H20Z"
                  />
                </svg>
                {{ this.$root.setlang.writer.newfile }}
              </button>
            </td>
          </tr>
        </tbody>
      </table>
      <div style="display: flex; flex-direction: column; align-items: flex-end; padding-right: 12px;">
        <SortWidget v-model="sorttype" />
      </div>
      <hr />

      <div v-if="listSort.length" class="library-grid">
        <article v-for="(item, index) in listSort" :key="index" class="book-card">
          <button class="book-open" @click="setLiveQuery(item)">
            <span class="book-cover">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path
                  d="M19 2L14 6.5V17.5L19 13V2M6.5 5C4.55 5 2.45 5.4 1 6.5V21.16C1 21.41 1.25 21.66 1.5 21.66C1.6 21.66 1.65 21.59 1.75 21.59C3.1 20.94 5.05 20.5 6.5 20.5C8.45 20.5 10.55 20.9 12 22C13.35 21.15 15.8 20.5 17.5 20.5C19.15 20.5 20.85 20.81 22.25 21.56C22.35 21.61 22.4 21.59 22.5 21.59C22.75 21.59 23 21.34 23 21.09V6.5C22.4 6.05 21.75 5.75 21 5.5V19C19.9 18.65 18.7 18.5 17.5 18.5C15.8 18.5 13.35 19.15 12 20V6.5C10.55 5.4 8.45 5 6.5 5Z" />
              </svg>
              <span class="cover-title">{{ item.title || this.$root.setlang.writer.settings }}</span>
            </span>
            <span class="book-details">
              <span class="title">{{ item.title || this.$root.setlang.writer.settings }}</span>
              <span v-if="item.description" class="author">{{ item.description }}</span>
              <span class="book-updated">{{ $root.niceDate(item.lastupdated) }}</span>
            </span>
          </button>
          <button
            class="book-delete"
            :aria-label="this.$root.setlang.confirmmodal.confirmdelete"
            :title="this.$root.setlang.confirmmodal.confirmdelete"
            @click="deleteItem(item)"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M19,4H15.5L14.5,3H9.5L8.5,4H5V6H19M6,19A2,2 0 0,0 8,21H16A2,2 0 0,0 18,19V7H6V19Z" />
            </svg>
          </button>
        </article>
      </div>
      <div v-else class="empty-library">
        <p>{{ this.$root.setlang.writer.intro }}</p>
      </div>
    </div>
  </div>

  <Writer v-if="$root.session.writer.selected" />
</template>

<script>
import Writer from "./Writer.vue";
import SortWidget from "../universal/SortWidget.vue"; 
export default {
  name: "WriterHome",
  components: {
    Writer,
    SortWidget
  },
  computed: {
    listSort() {
      let list = this.toollist ? [...this.toollist] : [];
      if (this.sorttype === "name-asc") {
        return list.sort((a, b) => a.title.localeCompare(b.title));
      }
      if (this.sorttype === "name-desc") {
        return list.sort((a, b) => b.title.localeCompare(a.title));
      }
      if (this.sorttype === "lastupdated-asc") {
        return list.sort((a, b) => a.lastupdated - b.lastupdated);
      }
      if (this.sorttype === "lastupdated-desc") {
        return list.sort((a, b) => b.lastupdated - a.lastupdated);
      }
      return list;
    },
  },
  data() {
    return {
      toollist: this.$root.useObservable(
        this.$root.liveQuery(async () => await this.$root.db.Writer.toArray())
      ),
      sorttype: "lastupdated-desc",
    };
  },

  methods: {
    async addItem() {
      let obj = {};
      obj.title = "";
      obj.description = "";
      obj.files = [];
      obj.uuid = this.$root.uuid(); // genertate your own UUID so thta you can update the   db
      await this.$root.AddRecord("Writer", obj);
      this.setLiveQuery(obj);
    },
    setLiveQuery(item) {
      this.$root.session.writer.selected = this.$root.useObservable(
        this.$root.liveQuery(
          async () => await this.$root.db.Writer.get(item.uuid)
        )
      );
    },
    deleteItem(item) {
      this.$swal({
        title: this.$root.setlang.confirmmodal.confirmdelete,
        text: this.$root.setlang.confirmmodal.noundo,
        icon: "question",
        showCancelButton: true,
        confirmButtonColor: "#3085d6",
        cancelButtonColor: "#d33",
        confirmButtonText: this.$root.setlang.confirmmodal.confirmbtn,
        cancelButtonText: this.$root.setlang.confirmmodal.cancelbtn,
      }).then((result) => {
        if (result.isConfirmed) {
          this.recursiveDelete(item.files);
          this.$root.DeleteRecord("Writer", item.uuid);

          this.$swal(
            this.$root.setlang.confirmmodal.success,
            this.$root.setlang.confirmmodal.successfeedback,
            "success"
          );
        }
      });
    },
    recursiveDelete(list) {
      /// TODO : uhhh as we have the writer ID this could be done with that?? Why did I do this?
      list.forEach((element) => {
        if (element.children) {
          this.recursiveDelete(element.children);
        }
        this.$root.DeleteRecord("Files", element.uuid);
      });
    },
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
  inset: 0;
  width: 100%;
  overflow-y: auto;
  background: var(--window);
}

.wavemaker_info_box {
  max-width: 1280px;
  margin: 0 auto;
  padding: clamp(28px, 5vw, 64px);
}

h1 {
  margin: 0;
  font-family: var(--pagefont);
  font-size: clamp(2rem, 4vw, 3rem);
  letter-spacing: -0.03em;
}

hr {
  margin: var(--space-4) 0 var(--space-5);
  border: 0;
  border-top: 1px solid var(--c5);
}

.library-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: var(--space-6) var(--space-5);
}

.book-card {
  position: relative;
  min-width: 0;
}

.book-open {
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

.book-cover {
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

.book-cover svg {
  width: 36px;
  height: 36px;
  fill: var(--primary);
}

.cover-title {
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

.book-open:hover .book-cover,
.book-open:focus-visible .book-cover {
  transform: translateY(-4px);
  box-shadow: 0 18px 34px rgba(0, 0, 0, 0.34);
}

.book-details {
  display: grid;
  gap: var(--space-1);
  padding: var(--space-3) var(--space-1) 0;
}

.title {
  overflow: hidden;
  font-family: var(--pagefont);
  font-size: 1rem;
  font-weight: 700;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.author,
.book-updated {
  overflow: hidden;
  color: var(--c3);
  font-size: 0.8rem;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.book-delete {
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

.book-delete svg {
  width: 18px;
  height: 18px;
  fill: currentColor;
}

.book-delete:hover,
.book-delete:focus-visible {
  border-color: var(--danger);
  background: var(--danger);
  color: var(--danger-f);
}

.empty-library {
  display: grid;
  min-height: 240px;
  place-items: center;
  padding: var(--space-6);
  border: 1px dashed var(--c5);
  border-radius: var(--radius-md);
  color: var(--c3);
  text-align: center;
}

@media (max-width: 600px) {
  .wavemaker_info_box {
    padding: var(--space-4);
  }

  .library-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-4);
  }
}
</style>
