<script lang="ts" setup>
  import QrcodeVue from 'qrcode.vue'
  import {ref} from "vue";

  const lensPrescription = ref({
    OD: {
      SPH: '0',
      CYL: '0',
      AXIS: '0',
    },
    OS: {
      SPH: '0',
      CYL: '0',
      AXIS: '0',
    },
  })
  const lensJsonStr = ref('')

  function padNumber (num: string): string {
    const numstrParts = `${num}`.split('.')

    if (numstrParts.length > 0) {
      numstrParts[0] = `${Number(numstrParts[0])}`
    }

    if (numstrParts.length == 2) {
      let substr = numstrParts[1]!.slice(0, 2)
      if (substr.length == 1) {
        substr = `${substr}0`
      }
      numstrParts[1] = substr
    } else {
      numstrParts[1] = '00'
    }
    return numstrParts.join('.')
  }

  function calibrationJsonBuilder (): string {
    const lensCalData = {
      LS: padNumber(lensPrescription.value.OS.SPH),
      LC: padNumber(lensPrescription.value.OS.CYL),
      LA: padNumber(lensPrescription.value.OS.AXIS),
      RS: padNumber(lensPrescription.value.OD.SPH),
      RC: padNumber(lensPrescription.value.OD.CYL),
      RA: padNumber(lensPrescription.value.OD.AXIS),
    }
    console.log(lensCalData)
    return JSON.stringify([
      'i610_EL',
      '1',
      btoa(JSON.stringify(lensCalData)),
    ])
  }

  function updateQrcode () {
    lensJsonStr.value = calibrationJsonBuilder()
  }

  function numberValidator (value: string): string | boolean {
    return value.match(/^-?[0-9]+(.[0-9]{0,2})?$/) == null ? 'ERR' : true
  }

</script>

<template>
  <v-container class="main-container" fluid>
    <v-row class="lens-row">
      <v-col>
        <v-card class="lens-card">
          <v-card-title>Lens prescription</v-card-title>
          <v-card-text>
            <v-form>
              <v-table>
                <thead>
                  <tr>
                    <td />
                    <td>SPH</td>
                    <td>CYL</td>
                    <td>AXIS</td>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td>OD</td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OD.SPH"
                        label="SPH"
                        :rules="[numberValidator]"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OD.CYL"
                        label="CYL"
                        :rules="[numberValidator]"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OD.AXIS"
                        label="AXIS"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                  </tr>
                  <tr>
                    <td>OS</td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OS.SPH"
                        label="SPH"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OS.CYL"
                        label="CYL"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                    <td>
                      <v-text-field
                        v-model="lensPrescription.OS.AXIS"
                        label="AXIS"
                        @update:model-value="updateQrcode()"
                      />
                    </td>
                  </tr>
                </tbody>
              </v-table>
            </v-form>
          </v-card-text>
        </v-card>
      </v-col>
      <v-col>
        <v-card class="lens-card">
          <v-card-title>Calibration QR</v-card-title>
          <v-card-text>
            <v-container class="lens-qr-container" flex>
              <v-row>
                <v-col>
                  <QrcodeVue
                    class="lens-qr"
                    render-as="svg"
                    :size="150"
                    :value="lensJsonStr"
                  />
                </v-col>
                <v-col>
                  NOTE: Known supported envelope<br>
                  -7.00 &lt;&equals; SPH &lt;&equals; 2.00<br>
                  -4.00 &lt;&equals; CYL &lt;&equals; 0.00<br>
                </v-col>
              </v-row>
            </v-container>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>
