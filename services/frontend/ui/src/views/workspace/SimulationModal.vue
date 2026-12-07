<template>
  <v-dialog
    v-model="dialog"
    persistent
    no-click-animation
    max-width="600"
  >
    <v-card>
      <v-card-title>{{ $t('workspace.content.datatables.simulation.create.dialog.title') }}</v-card-title>
      <v-form
        ref="simulationForm"
        v-model="valid"
        lazy-validation
        @submit.prevent="saveItem"
      >
        <v-card-text>
          <v-text-field
            v-model="simulation.name"
            label="Nom"
            :rules="[rules.required]"
          />
          <v-textarea
            v-model="simulation.description"
            label="Description"
          />
          <v-select
            v-model="siteId"
            :items="siteList"
            :label="$t('workspace.content.datatables.simulation.create.dialog.site')"
            item-text="name"
            item-value="id"
            clearable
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
            v-model="climaticYearId"
            :items="climaticYears"
            :label="$t('workspace.content.datatables.simulation.create.dialog.climatic_year')"
            item-text="name"
            item-value="id"
            clearable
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
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn
            color="grey"
            text
            @click="cancelModal"
          >
            {{ $t('workspace.content.datatables.simulation.create.dialog.btn_cancel') }}
          </v-btn>
          <v-btn
            outlined
            color="green"
            type="submit"
            :disabled="!valid"
          >
            {{ $t('workspace.content.datatables.simulation.create.dialog.btn_create') }}
          </v-btn>
        </v-card-actions>
      </v-form>
    </v-card>
  </v-dialog>
</template>

<script>
  import { mapGetters } from 'vuex'
  import { deepCopy } from '@/plugins/utils'
  import { defaultSoldedStock } from '@/store/modules/report'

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
        simulation: {},
        siteId: null,
        climaticYearId: null,
        climaticYears: [],
        valid: true,
        rules: {
          required: (value) => !!value || this.$t('validation.required'),
          number: (value) => (!isNaN(value) && isFinite(value)) || this.$t('validation.number'),
        },
      }
    },
    watch: {
      item: {
        immediate: true,
        handler(newValue, oldValue) {
          if (newValue != null) {
            this.simulation = deepCopy(newValue)
            // pré-rempli : site + année climatique (simulation existante, mode édition)
            this.siteId = newValue.site || null
            this.climaticYearId = newValue.climaticYear || null
            if (this.siteId) {
              this.climaticYears = this.getClimaticYearList(this.siteId)
            }
          }
        },
      },
    },
    computed: {
      ...mapGetters('referential', {
        siteList: 'siteList',
        getClimaticYearList: 'climaticYearList',
      }),
    },
    methods: {
      handleSiteChange(id) {
        // même pattern que SticModal : changement de site → ré-initialiser l'année
        this.climaticYearId = null
        this.climaticYears = id ? this.getClimaticYearList(id) : []
      },
      cancelModal() {
        this.clearItem()
        this.$emit('cancel-modal', 'simulation')
      },
      clearItem() {
        this.$refs.simulationForm.reset()
        this.simulation = {}
        this.siteId = null
        this.climaticYearId = null
        this.climaticYears = []
      },
      saveItem() {
        if (this.$refs.simulationForm.validate()) {
          const sim = {
            name: '',
            site: null,
            climaticYear: null,
            lastModifiedDate: '',
            loaded: false,
            farm: {
              rotations: [],
              totalAvailablePastureByPeriod: null,
              dimensioning: {
                SAU: null,
                constrainedSurfaces: { irrigable: null, ploughable: null, superficial: null, reachable: null },
              },
            },
            barn: {
              initialStocks: [],
              stockByPeriod: [],
              refusalRate: 0,
              totalStrawStockProducted: 0,
            },
            herd: {
              batchs: [],
            },
            report: {
              soldedStock: defaultSoldedStock(),
            },
          }
          sim.name = this.simulation.name
          sim.description = this.simulation.description
          sim.site = this.siteId
          sim.climaticYear = this.climaticYearId

          this.$emit('add-item', { dialogName: 'simulation', item: deepCopy(sim) })
          this.$toast({
            message: this.$t('workspace.content.datatables.simulation.create.dialog.add_success'),
            type: 'success',
            timeout: 3000,
          })
          this.cancelModal()
        } else {
          this.$toast({
            message: this.$st('workspace.content.datatables.simulation.create.dialog.add_error'),
            type: 'warning',
            timeout: 5000,
          })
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
