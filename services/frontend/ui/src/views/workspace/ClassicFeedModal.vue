<template>
  <div>
    <v-dialog
      v-model="showModal"
      max-width="600px"
      persistent
      no-click-animation
    >
      <template v-slot:activator="{ on }">
        <v-btn
          color="green"
          outlined
          v-on="on"
        >
          {{ $t('workspace.content.datatables.classicFeed.create.btn') }}
        </v-btn>
      </template>
      <v-card>
        <v-card-title>
          <span class="text-h5"> {{ $t('workspace.content.datatables.classicFeed.create.dialog.title') }} </span>
        </v-card-title>

        <!-- <v-card-text>
          <v-container>
            <v-row>
              <v-col
                cols="12"
                md="6"
                sm="12"
              > -->

        <v-form
          ref="workspaceClassicFeedForm"
          v-model="valid"
          lazy-validation
          @submit.prevent="saveItem"
        >
          <v-card-text>
            <!-- ticket 1 (a) — copier une carte ration existante (pattern AnimalProfileModal) -->
            <v-sheet
              v-if="!copyDisabled"
              elevation="2"
              class="pa-4 mb-4"
            >
              <v-subheader>
                {{ $t('workspace.content.datatables.classicFeed.create.dialog.subheader.copy') }}
              </v-subheader>
              <!-- ticket 1 (a) — proposer les cartes du référentiel ET les custom (getter fusionné) -->
              <v-autocomplete
                v-model="feedItemToCopy"
                :items="classicFeedList"
                :label="$t('workspace.content.datatables.classicFeed.create.dialog.feed_to_copy')"
                item-text="name"
                dense
                filled
                return-object
                clearable
                class="autocomplet-transparent-background"
              />
              <v-row
                justify="end"
                class="mt-2"
              >
                <v-btn
                  color="primary"
                  outlined
                  :disabled="!feedItemToCopy"
                  @click="copyFeedItem"
                >
                  {{ $t('btn.copy') }}
                </v-btn>
              </v-row>
            </v-sheet>

            <v-text-field
              v-model="feedItem.name"
              :rules="[rules.required]"
              :label="$t('workspace.content.datatables.classicFeed.create.dialog.name')"
              required
            />

            <!-- ticket 1 (b) — afficher le code de stock en bout de ligne (ex. « Foin (FH) ») -->
            <v-select
              v-model="feedItem.correspondingStock"
              :items="barnStockItems"
              item-value="code"
              :label="$t('workspace.content.datatables.classicFeed.create.dialog.correspondingStock')"
              :rules="[rules.required, rules.validStock]"
              :no-data-text="$t('validation.noData')"
            >
              <template v-slot:selection="{ item: selItem, index }">
                <span v-if="index === 0 && selItem"> {{ selItem.name }} ({{ selItem.code }}) </span>
                <template v-else-if="index > 0"> {{ selItem.name }} ({{ selItem.code }}) </template>
              </template>
              <template v-slot:item="{ item: optItem }">
                <span>{{ optItem.name }} ({{ optItem.code }})</span>
              </template>
            </v-select>

            <v-subheader>
              {{ $t('workspace.content.datatables.classicFeed.create.dialog.nutritional_values') }}
            </v-subheader>

            <v-row>
              <v-col
                v-for="(value, key) in feedItem.nutritional_values"
                :key="key"
                cols="12"
                md="6"
              >
                <v-text-field
                  v-model.number="feedItem.nutritional_values[key]"
                  :label="key"
                  :rules="[rules.number]"
                  type="number"
                  min="0"
                  hide-spin-buttons
                />
              </v-col>
            </v-row>
          </v-card-text>
          <!-- </v-col>
            </v-row>
          </v-container>
        </v-card-text> -->

          <v-card-actions>
            <v-spacer />
            <v-btn
              color="grey"
              text
              @click="cancelModal"
            >
              {{ $t('workspace.content.datatables.classicFeed.create.dialog.btn_cancel') }}
            </v-btn>
            <v-btn
              color="primary"
              type="submit"
              outlined
              :disabled="!valid"
            >
              {{ $t('workspace.content.datatables.classicFeed.create.dialog.btn_create') }}
            </v-btn>
          </v-card-actions>
        </v-form>
      </v-card>
    </v-dialog>
  </div>
</template>
<script>
  import { mapGetters } from 'vuex'
  import { deepCopy } from '@/plugins/utils'

  export default {
    name: 'ClassicFeedModal',
    props: {
      item: {
        type: null,
        required: true,
      },
      forceOpen: {
        type: Boolean,
        required: true,
      },
    },
    data() {
      return {
        showModal: false,
        valid: true,
        feedItem: null,
        feedItemToCopy: null,
        copyDisabled: false,
        rules: {
          required: (value) => !!value || this.$t('validation.required'),
          number: (value) => (!isNaN(value) && isFinite(value)) || this.$t('validation.number'),
          validStock: (value) =>
            !value || this.barnStockItems.some((stock) => stock.code === value) || this.$t('validation.validStock'),
        },
      }
    },
    watch: {
      item: {
        immediate: true,
        handler(newValue, oldValue) {
          if (newValue != null) {
            // édition : on désactive le bloc « copier » (pattern AnimalProfileModal)
            this.feedItem = newValue
            this.copyDisabled = true
          } else {
            // création
            this.feedItem = {
              name: '',
              correspondingStock: '',
              nutritional_values: {
                UEL: 0,
                UEB: 0,
                UEM: 0,
                UFL: 0,
                PDI_inf: 0,
                UFV: 0,
                PDIN: 0,
                PDIE: 0,
                rejection: 0,
              },
            }
            this.feedItemToCopy = null
            this.copyDisabled = false
          }
        },
      },
      forceOpen: {
        immediate: true,
        handler(newValue, oldvalue) {
          if (newValue === true) {
            this.showModal = true
          }
        },
      },
    },
    computed: {
      ...mapGetters('referential', {
        barnStockItems: 'barnStockItemList',
        // ticket 1 (a) — cartes du référentiel + custom (même getter que le select Troupeau)
        classicFeedList: 'classicFeedList',
      }),
    },
    methods: {
      // ticket 1 (a) — pré-remplit le formulaire avec les valeurs de la carte source
      copyFeedItem() {
        const source = this.feedItemToCopy
        if (!source) return
        this.feedItem = {
          name: source.name + ' (copie)',
          correspondingStock: source.correspondingStock,
          nutritional_values: deepCopy(source.nutritional_values),
        }
        // on vide le select pour que l'utilisateur puisse choisir une autre source
        this.feedItemToCopy = null
      },
      cancelModal() {
        this.showModal = false
        this.clearFeedItem()
        this.$emit('cancel-modal', 'classicFeed')
      },
      clearFeedItem() {
        this.feedItem = {
          name: '',
          correspondingStock: '',
          nutritional_values: {
            UEL: 0,
            UEB: 0,
            UEM: 0,
            UFL: 0,
            PDI_inf: 0,
            UFV: 0,
            PDIN: 0,
            PDIE: 0,
            rejection: 0,
          },
        }
        this.feedItemToCopy = null
        this.copyDisabled = false
        this.oldFeedItem = null
        this.$refs.workspaceClassicFeedForm.resetValidation()
      },
      saveItem() {
        if (this.$refs.workspaceClassicFeedForm.validate()) {
          // on ne persiste pas l'id dérivé (ticket 1 §2.4) ni la source copiée
          const item = { ...this.feedItem }
          if (item.id !== undefined) delete item.id
          this.$emit('add-item', { dialogName: 'classicFeed', item })
          this.showModal = false
          this.clearFeedItem()
        } else {
          return false
        }
      },
    },
  }
</script>
