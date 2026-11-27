<template>
  <div class="wavemaker_welcome" v-if="this.$root.setlang">
    <div class="wavemakerForm">
      <div style="text-align:center">
        <svg id="wavemaker_logo" version="1.1" viewBox="0 0 24 24" height="50" width="50">
          <path d="M0 0h24v24H0V0z" fill="none" />
          <g transform="matrix(0.046875,0,0,0.04604639,-1.951887,-3.0598516)">
            <g id="_921457168">
              <path class="wavemaker_logo-top"
                d="M 464.632,212.901 337.566,83.292 c -22.014,-22.454 -57.758,-22.454 -79.771,0 l -126.63,129.386 c -7.411,7.559 -7.411,19.563 0,27.122 l 38.359,39.127 25.5,24.232 c 7.628,7.114 19.18,7.114 26.808,0 l 51.219,-48.242 c 14.167,-13.338 35.744,-13.338 49.693,0 l 51.219,48.242 c 7.629,7.114 19.18,7.114 26.809,0 l 25.501,-24.232 38.359,-38.904 c 7.193,-7.337 7.193,-19.563 0,-27.122 z" />
              <path class="wavemaker_logo-bottom"
                d="m 58.804,367.853 198.991,202.973 c 22.013,22.452 57.757,22.452 79.771,0 L 536.557,367.853 c 34.437,-35.125 10.244,-45.574 -15.039,-70.029 L 490.35,267.59 c -7.409,-7.336 -19.18,-7.113 -26.808,0 l -51.218,48.242 c -14.169,13.339 -35.744,13.339 -49.694,0 L 311.411,267.59 c -7.575,-7.113 -19.233,-7.113 -26.809,0 l -51.219,48.242 c -14.167,13.339 -35.744,13.339 -49.693,0 L 132.471,267.59 c -7.576,-7.113 -19.233,-7.113 -26.809,0 l -28.77,27.123 c -26.37,24.899 -54.05,36.236 -18.088,73.14 z" />
            </g>
          </g>
        </svg>
        <div class="softwareName">Wavemaker Cards</div>
        <div>Version 4 ({{ this.$root.myPackage.version }}) </div>
        <h3>{{ this.$root.setlang.welcome.info }}</h3>
      </div>


      <button class="interfaceBtn fullw text-left focuson" @click="MakeSettings">
        <svg viewBox="0 0 24 24">
          <path d="M10,16.5V7.5L16,12M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2Z" />
        </svg>
        <span>{{ this.$root.setlang.welcome.getstarted }}</span>
      </button>


      <button @click="$root.$data.popup.name = 'GoogleDrive'" class="interfaceBtn fullw text-left "
        :title="this.$root.setlang.welcome.loadgoogle">
        <svg viewBox="0 0 24 24">
          <path
            d="M13.75,9H16.14L19,14H16.05L13.5,9.46M18.3,17H12.75L14.15,14.5H19.27L19.53,14.96M11.5,17L10.4,14.86L13.24,9.9L14.74,12.56L12.25,17M20,6H12L10,4H4C2.89,4 2,4.89 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V8C22,6.89 21.1,6 20,6Z" />
        </svg>

        <span>{{ this.$root.setlang.welcome.loadgoogle }}</span>
      </button>



      <button @click="$root.file_loadDB" class="interfaceBtn fullw text-left"
        :title="this.$root.setlang.welcome.loadfile">
        <svg viewBox="0 0 24 24">
          <path
            d="M19,20H4C2.89,20 2,19.1 2,18V6C2,4.89 2.89,4 4,4H10L12,6H19A2,2 0 0,1 21,8H21L4,8V18L6.14,10H23.21L20.93,18.5C20.7,19.37 19.92,20 19,20Z" />
        </svg>
        <span>{{ this.$root.setlang.welcome.loadfile }}</span>
      </button>




      <div class="languages">
        <select v-model="this.$root.lang" @change="this.$root.switchLang()">
          <option v-for="(k, i) in Object.keys(this.$root.language).sort()" :key="i" :value="k">
            {{ k }}
            ({{ this.$root.language[k].info.name }})
          </option>

        </select>



      </div>
      
      <a href="https://www.patreon.com/1984092/join" target="_blank" class="patreonBtn" title="Support Via Patreon">
    
        <span>💰 Support Via Patreon</span>
      </a>
      <div>
        <label>{{ this.$root.setlang.welcome.legacy }}</label>
        <button class="interfaceBtn fullw text-left" @click="$root.v3import = true">
          <svg viewBox="0 0 24 24">
            <path
              d="M20 6H2V2H20V6M16.5 12H15V17L18.61 19.16L19.36 17.94L16.5 16.25V12M23 16C23 19.87 19.87 23 16 23C13.62 23 11.53 21.81 10.26 20H3V7H19V9.68C21.36 10.81 23 13.21 23 16M8 12H10.26C10.83 11.19 11.56 10.5 12.41 10H8.5C8.22 10 8 10.22 8 10.5V12M21 16C21 13.24 18.76 11 16 11S11 13.24 11 16 13.24 21 16 21 21 18.76 21 16Z" />
          </svg>
          {{ this.$root.setlang.welcome.v3import }}</button>
      </div>
      <div class="welcome-update">
        <h2>App Updates</h2>
        <p>
          Clear all cached data and force reload from server. Use this if you're experiencing issues or want to ensure you have the latest version.
        </p>
        <ForceUpdateButton
          confirm-message="This will clear all cached app data and reload. Your project data will be preserved. Continue?"
        />

      </div>

      <div class="welcome-privacy"><a href="privacy.html" target="_blank">Privacy Policy</a></div>
    </div>
  </div>
</template>

<script>
import ForceUpdateButton from '@/components/ForceUpdateButton.vue'
export default {
  name: "welcomeSettings",
  components:{
    ForceUpdateButton
  },
  data() {
    return {
    }
  },
  methods: {
    MakeSettings() {
      let obj = JSON.parse(JSON.stringify(this.$root.SettingsTemplate))
      obj.uuid = this.$root.uuid();
      obj.ProjectName = this.$root.setlang.start.projectlabel
      this.$root.AddRecord("Settings", obj);

      this.$root.session.settings = this.$root.useObservable(this.$root.liveQuery(async () => await this.$root.db.Settings.get(obj.uuid)))
    }



  }
}

</script>

<style scoped>
.wavemaker_welcome {
  width: min(560px, calc(100vw - 32px));
  max-width: none;
  margin: clamp(24px, 7vh, 72px) auto;
  padding: 0;
}

.wavemakerForm {
  padding: clamp(24px, 5vw, 40px);
  border: 1px solid var(--c5);
  border-radius: var(--radius-lg);
  background: var(--display-window);
  color: var(--display-window-f);
  box-shadow: var(--shadow-raised);
}

.wavemakerForm > div:first-child {
  margin-bottom: var(--space-5);
}

.focuson {
  min-height: 56px;
  height: auto;
  background-color: var(--primary);
  color: var(--primary-f);
  fill: var(--primary-f);
  font-size: 1.5rem;
  padding: var(--space-3) var(--space-3) var(--space-3) 58px;
}

.focuson svg {
  height: 28px;
  width: 28px;
  left: 16px;
}

.focuson:hover,
.focuson:active,
.focuson:focus {
  background-color: var(--button-hover);
  color: var(--button-hover-f);
  fill: var(--button-hover-f);
}

.softwareName {
  font-size: clamp(2rem, 6vw, 2.75rem);
  font-weight: 700;
  letter-spacing: -0.03em;
}

.welcome-update {
  margin-top: var(--space-5);
  padding: var(--space-4);
  border: 1px solid var(--c5);
  border-radius: var(--radius-md);
  background: var(--window);
  color: var(--window-f);
}

.welcome-update h2 {
  margin: 0 0 var(--space-2);
}

.welcome-update p {
  margin: 0 0 var(--space-3);
}

.welcome-privacy {
  padding-top: var(--space-4);
  text-align: center;
}

.languages {
  padding: var(--space-4) 0;
  text-align: center;
}

select {
  min-height: 40px;
  padding: var(--space-2) var(--space-3);
  border: 1px solid var(--c5);
  border-radius: var(--radius-sm);
  background: var(--window);
  color: var(--window-f);
}

.patreonBtn {
  display: block;
  width: 100%;
  margin: var(--space-3) 0;
  padding: var(--space-3);
  border: 1px solid var(--c5);
  border-radius: var(--radius-sm);
  background: var(--window);
  color: var(--window-f);
  text-align: center;
  text-decoration: none;
  transition: background-color var(--motion-fast), color var(--motion-fast);
}

.patreonBtn:hover,
.patreonBtn:focus-visible {
  background: var(--primary);
  color: var(--primary-f);
}
</style>