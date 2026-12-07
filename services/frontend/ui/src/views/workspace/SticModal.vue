<template>
  <v-dialog
    v-model="dialog"
    persistent
    fullscreen
  >
    <v-card>
      <v-card-title>
        <span
          v-if="!copyDisabled"
          class="text-h5"
        >
          {{ $t('workspace.content.datatables.stic.create.dialog.create_title') }}
        </span>
        <span
          v-if="copyDisabled"
          class="text-h5"
        >
          {{ $t('workspace.content.datatables.stic.create.dialog.update_title') }}
        </span>
      </v-card-title>
      <v-form
        ref="sticForm"
        v-model="valid"
        lazy-validation
        @submit.prevent="saveItem"
      >
        <v-card-text>
          <v-row>
            <v-col cols="4">
              <v-sheet
                elevation="2"
                class="pa-6"
              >
                <v-subheader>{{ $t('workspace.content.datatables.stic.create.dialog.subheader.copy') }}</v-subheader>
                <v-row justify="center">
                  <v-col cols="10">
                    <v-select
                      v-model="site"
                      :items="siteList"
                      :label="$t('workspace.content.datatables.stic.create.dialog.site')"
                      item-text="name"
                      item-value="id"
                      clearable
                      :disabled="copyDisabled"
                      @change="handleSiteChange"
                    >
                      <template v-slot:item="{ item }">
                        <base-metadata-tooltip
                          :description="item.description"
                          :source="item.source"
                          :updated-at="item.updated_at"
                        >
                          {{ item.name }}
                        </base-metadata-tooltip>
                      </template>
                    </v-select>
                    <v-select
                      v-model="climaticYear"
                      :items="sourceClimaticYears"
                      :label="$t('workspace.content.datatables.stic.create.dialog.climatic_year')"
                      item-text="name"
                      item-value="id"
                      clearable
                      :disabled="copyDisabled"
                      @change="handleCYchange"
                    >
                      <template v-slot:item="{ item }">
                        <base-metadata-tooltip
                          :description="item.description"
                          :updated-at="item.updated_at"
                        >
                          {{ item.name }}
                        </base-metadata-tooltip>
                      </template>
                    </v-select>

                    <v-autocomplete
                      v-model="sticToCopy"
                      :items="sticList"
                      :label="$t('workspace.content.datatables.stic.create.dialog.stic_to_copy')"
                      item-text="name"
                      item-value="id"
                      dense
                      filled
                      return-object
                      class="autocomplet-transparent-background"
                      :disabled="copyDisabled"
                    />
                  </v-col>
                </v-row>
                <v-row justify="end">
                  <v-btn
                    color="primary"
                    outlined
                    :disabled="copyDisabled"
                    @click="copyStic"
                  >
                    {{ $t('btn.copy') }}
                  </v-btn>
                </v-row>
              </v-sheet>
              <v-divider class="mt-5" />
              <v-subheader>
                {{ $t('workspace.content.datatables.stic.create.dialog.subheader.target') }}
              </v-subheader>
              <v-sheet
                elevation="2"
                class="pa-6"
              >
                <v-select
                  v-model="targetSiteId"
                  :items="siteList"
                  :label="$t('workspace.content.datatables.stic.create.dialog.target_site')"
                  item-text="name"
                  item-value="id"
                  clearable
                  @change="handleTargetSiteChange"
                >
                  <template v-slot:item="{ item }">
                    <base-metadata-tooltip
                      :description="item.description"
                      :source="item.source"
                      :updated-at="item.updated_at"
                    >
                      {{ item.name }}
                    </base-metadata-tooltip>
                  </template>
                </v-select>
                <v-select
                  v-model="stic.climatic_year_id"
                  :items="targetClimaticYears"
                  :label="$t('workspace.content.datatables.stic.create.dialog.target_climatic_year')"
                  item-text="name"
                  item-value="id"
                  clearable
                  :rules="[rules.requiredTarget]"
                >
                  <template v-slot:item="{ item }">
                    <base-metadata-tooltip
                      :description="item.description"
                      :updated-at="item.updated_at"
                    >
                      {{ item.name }}
                    </base-metadata-tooltip>
                  </template>
                </v-select>
              </v-sheet>
              <v-divider class="mt-5" />
              <v-subheader>
                {{ $t('workspace.content.datatables.stic.create.dialog.subheader.pasture_type') }}
              </v-subheader>
              <v-sheet
                elevation="2"
                class="pa-6"
              >
                <!-- select -->
                <v-select
                  v-model="stic.pasture_type"
                  :items="pastureTypeList"
                  :label="$t('workspace.content.datatables.stic.create.dialog.pasture_select')"
                  item-text="name"
                  item-value="id"
                  return-object
                  clearable
                />
              </v-sheet>
            </v-col>
            <v-col>
              <v-tabs
                centered
                color="primary"
                fixed-tabs
              >
                <v-tab
                  v-for="(tab, tabIndex) in ['infos', 'productions']"
                  :key="tabIndex"
                >
                  {{ $t('workspace.content.datatables.stic.create.dialog.tabs.' + tab) }}
                </v-tab>
                <v-tab-item>
                  <v-sheet
                    elevation="2"
                    class="pa-6"
                  >
                    <v-text-field
                      v-model="stic.name"
                      :label="$t('workspace.content.datatables.stic.create.dialog.name')"
                      required
                    />

                    <v-text-field
                      v-model="stic.type"
                      :label="$t('workspace.content.datatables.stic.create.dialog.type')"
                      required
                    />
                    <v-text-field
                      v-model="stic.rendement"
                      :label="$t('workspace.content.datatables.stic.create.dialog.rendement')"
                    />
                    <v-text-field
                      v-model="stic.designation"
                      :label="$t('workspace.content.datatables.stic.create.dialog.designation')"
                    />
                    <v-text-field
                      v-model="stic.RU"
                      :label="$t('workspace.content.datatables.stic.create.dialog.RU')"
                    />
                    <v-text-field
                      v-model="stic.IN"
                      :label="$t('workspace.content.datatables.stic.create.dialog.IN')"
                    />
                    <v-text-field
                      v-model="stic.ITK"
                      :label="$t('workspace.content.datatables.stic.create.dialog.ITK')"
                    />
                    <v-text-field
                      v-model="stic.detail_ITK"
                      :label="$t('workspace.content.datatables.stic.create.dialog.detail_ITK')"
                    />
                    <v-text-field
                      v-model="stic.source"
                      :label="$t('workspace.content.datatables.stic.create.dialog.source')"
                    />
                    <v-textarea
                      v-model="stic.resume"
                      :label="$t('workspace.content.datatables.stic.create.dialog.resume')"
                      rows="3"
                    />
                  </v-sheet>
                </v-tab-item>
                <v-tab-item>
                  <v-sheet elevation="2">
                    <v-data-table
                      :headers="periodHeaders"
                      :items="stic.stic_periods"
                      item-value="id"
                      class="elevation-1"
                      hide-default-footer
                      dense
                      :options="{ itemsPerPage: 13 }"
                    >
                      <template v-slot:[`item.production`]="{ item }">
                        <v-text-field
                          v-model.number="item.production"
                          :label="$t('workspace.content.datatables.stic.create.dialog.production')"
                          hide-details
                          dense
                          single-line
                          :rules="[rules.number]"
                          type="number"
                          min="0"
                          hide-spin-buttons
                        />
                      </template>
                      <template v-slot:[`item.farming_method`]="{ item }">
                        <v-select
                          v-model="item.farming_method"
                          :items="farmingMethods"
                          :item-text="formatFarmingMethod"
                          item-value="code"
                          :label="$t('workspace.content.datatables.stic.create.dialog.farming_method')"
                          hide-details
                          clearable
                          single-line
                          dense
                        />
                      </template>
                    </v-data-table>
                  </v-sheet>
                </v-tab-item>
              </v-tabs>
              <!-- <v-divider class="mt-5"></v-divider> -->
            </v-col>
          </v-row>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn
            color="grey"
            text
            @click="cancelModal"
          >
            {{ $t('btn.cancel') }}
          </v-btn>
          <v-btn
            color="primary"
            type="submit"
            outlined
            :disabled="!valid"
          >
            {{ $t('btn.save') }}
          </v-btn>
        </v-card-actions>
      </v-form>
    </v-card>
  </v-dialog>
</template>

<script>
  import { mapGetters } from 'vuex'
  import { deepCopy, transformToAppCode } from '@/plugins/utils'

  // TODO premettre la copie de baguette d'une année climatique et d'un site sur d'autre
  // déplacer le champ type de pature dans détail
  // faire une popup pour la copie de baguette et ajouter les select pour les sites et les années climatiques dans détail
  // empêcher la création sans site et année climatique
  export default {
    name: 'SticModal',
    props: {
      item: {
        type: null,
        required: true,
      },
      dialog: Boolean,
    },
    data() {
      return {
        sticList: [],
        sourceClimaticYears: [],
        targetSiteId: null,
        targetClimaticYears: [],
        sticToCopy: null,
        copyDisabled: false,
        stic: {},
        periodHeaders: [
          {
            text: this.$t('workspace.content.datatables.stic.create.dialog.period'),
            value: 'period_id',
            align: 'start',
          },
          { text: this.$t('workspace.content.datatables.stic.create.dialog.production'), value: 'production' },
          { text: this.$t('workspace.content.datatables.stic.create.dialog.farming_method'), value: 'farming_method' },
        ],
        valid: true,
        rules: {
          required: (value) => !!value || this.$t('validation.required'),
          requiredTarget: (value) =>
            !!value || this.$t('workspace.content.datatables.stic.create.dialog.target_climatic_year_required'),
          number: (value) => (!isNaN(value) && isFinite(value)) || this.$t('validation.number'),
        },
      }
    },
    watch: {
      item: {
        immediate: true,
        handler(newValue, oldValue) {
          if (newValue != null) {
            // update
            this.stic = newValue
            this.copyDisabled = true
            // le bloc cible est pré-rempli : site + années du site de la baguette
            const site = this.getSite(this.stic.climatic_year_id)
            this.targetSiteId = site ? site.id : null
            this.targetClimaticYears = site ? this.getClimaticYearList(site.id) : []
          } else {
            // create
            this.stic = {
              climatic_year_id: null,
              code: '',
              name: '',
              type: '',
              rendement: '',
              designation: '',
              RU: '',
              IN: '',
              ITK: '',
              detail_ITK: '',
              stic_periods: Array.from({ length: 13 }, (v, k) => ({
                id: k + 1,
                period_id: k + 1,
                prodcution: 0,
                farming_method: '',
              })),
              pasture_type: {},
              source: '',
              resume: '',
            }
            this.copyDisabled = false
            this.targetSiteId = null
            this.targetClimaticYears = []
          }
        },
      },
    },
    computed: {
      ...mapGetters('referential', {
        pastureTypeList: 'pastureTypeList',
        getSticList: 'sticList',
        siteList: 'siteList',
        getClimaticYearList: 'climaticYearList',
        farmingMethods: 'farmingMethodList',
        getSite: 'getSiteByClimaticYearId',
        getClimaticYearById: 'getClimaticYearById',
      }),

      site: {
        get() {
          if (this.copyDisabled) {
            const s = this.getSite(this.stic.climatic_year_id)
            this.handleSiteChange(s.id)
            return s
          }
          return {}
        },
        set(val) {},
      },
      climaticYear: {
        get() {
          if (this.copyDisabled) {
            const s = this.getClimaticYearById(this.stic.climatic_year_id)
            return s
          }
          return {}
        },
        set(val) {},
      },
    },
    methods: {
      formatFarmingMethod(item) {
        return item.code + ' - ' + item.name
      },

      handleSiteChange(id) {
        this.sourceClimaticYears = this.getClimaticYearList(id)
      },
      handleCYchange(id) {
        this.sticList = this.getSticList(id)
      },
      handleTargetSiteChange(id) {
        // même pattern que handleSiteChange (bloc source) : le changement de site
        // ré-initialise l'année cible et recharge les années du nouveau site
        this.stic.climatic_year_id = null
        this.targetClimaticYears = id ? this.getClimaticYearList(id) : []
      },
      copyStic() {
        if (!this.sticToCopy) {
          return
        }
        this.stic = deepCopy(this.sticToCopy)
        // nom suffixé « (copie) » — pattern ticket 5
        this.stic.name = this.stic.name + ' (copie)'
        // la baguette dupliquée prend l'année climatique cible
        // (si aucune cible choisie, elle garde l'année de la source)
        if (this.stic.climatic_year_id === null || this.stic.climatic_year_id === 0) {
          this.stic.climatic_year_id = this.sticToCopy.climatic_year_id
        }
        // le bloc cible est pré-rempli avec l'année climatique cible
        const site = this.getSite(this.stic.climatic_year_id)
        this.targetSiteId = site ? site.id : null
        this.targetClimaticYears = site ? this.getClimaticYearList(site.id) : []
        // les 13 périodes sont recopiées 1:1 depuis la source
        // (toujours 13 périodes, quel que soit le site — validé recette ticket 7)
        this.stic.stic_periods = this.sticToCopy.stic_periods.map((p, k) => ({
          id: k + 1,
          period_id: k + 1,
          production: p.production ?? p.prodcution ?? 0,
          farming_method: p.farming_method || '',
        }))
      },

      cancelModal() {
        this.clearItem()
        this.$emit('cancel-modal', 'stic')
      },
      clearItem() {
        this.$refs.sticForm.reset()
        this.stic = {}
      },
      saveItem() {
        if (this.$refs.sticForm.validate()) {
          if (this.stic.id) {
            delete this.stic.id
          }
          this.stic.code = transformToAppCode(this.stic.name)
          this.$emit('add-item', { dialogName: 'stic', item: deepCopy(this.stic) })
          this.clearItem()
        } else {
          return false
        }
      },
    },
  }
</script>

<style scoped>
  .v-text-field {
    margin-bottom: 16px;
  }
</style>
