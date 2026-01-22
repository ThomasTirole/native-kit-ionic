<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Mini Kit Natif</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <!-- Caméra / Import d'image -->
      <ion-list>
        <ion-item>
          <ion-label>Caméra / Import d'image</ion-label>
        </ion-item>
      </ion-list>

      <ion-button expand="block" @click="takePhoto">
        Caméra / Import d'image
      </ion-button>

      <!-- Input fichier pour le fallback Web -->
      <input
          ref="fileInput"
          type="file"
          accept="image/*"
          class="hidden-input"
          @change="onFileChange"
      />

      <img v-if="photo" :src="photo" class="preview" />

      <!-- Haptique -->
      <ion-list>
        <ion-item>
          <ion-label>Haptique (vibration)</ion-label>
        </ion-item>
      </ion-list>

      <ion-button expand="block" @click="vibrate">
        Vibrer (ou feedback visuel en Web)
      </ion-button>

      <!-- Réseau -->
      <ion-list>
        <ion-item>
          <ion-label>Statut réseau</ion-label>
        </ion-item>
        <ion-item>
          <ion-label>
            <p>En ligne : {{ isOnlineText }}</p>
            <p>Dernier statut : {{ networkStatus }}</p>
          </ion-label>
        </ion-item>
      </ion-list>

      <ion-button expand="block" @click="checkNetwork">
        Tester la connexion
      </ion-button>

      <!-- Préférences -->
      <ion-list>
        <ion-item>
          <ion-label>Préférences</ion-label>
        </ion-item>
        <ion-item>
          <ion-label>
            <p>Valeur stockée : {{ prefValue ?? 'Aucune valeur' }}</p>
          </ion-label>
        </ion-item>
      </ion-list>

      <ion-button expand="block" @click="savePref">
        Sauvegarder et relire une préférence
      </ion-button>

      <!-- Dernière action -->
      <ion-list>
        <ion-item>
          <ion-label>
            <p>Dernière action : {{ lastAction }}</p>
          </ion-label>
        </ion-item>
      </ion-list>

      <!-- Toast pour le statut réseau -->
      <ion-toast
          :is-open="showToast"
          :message="toastMessage"
          :duration="1500"
          position="bottom"
          @didDismiss="showToast = false"
      />
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButton,
  IonItem,
  IonLabel,
  IonList,
  IonToast
} from '@ionic/vue'

import { Capacitor } from '@capacitor/core'
import { Camera, CameraResultType, CameraSource } from '@capacitor/camera'
import { Haptics, ImpactStyle } from '@capacitor/haptics'
import { Network } from '@capacitor/network'
import { Preferences } from '@capacitor/preferences'

const photo = ref<string | null>(null)
const fileInput = ref<HTMLInputElement | null>(null)

const networkStatus = ref<string>('Inconnu')
const isOnline = ref<boolean | null>(null)

const prefValue = ref<string | null>(null)
const lastAction = ref<string>('Aucune action pour le moment')

// Toast
const showToast = ref(false)
const toastMessage = ref('')

// Texte lisible pour l'état en ligne / hors ligne
const isOnlineText = computed(() => {
  if (isOnline.value === null) return 'Inconnu'
  return isOnline.value ? 'Oui' : 'Non'
})

// 📷 Caméra : natif ➜ Camera, Web ➜ input file
async function takePhoto() {
  const isNative = Capacitor.isNativePlatform()
  const hasCamera = Capacitor.isPluginAvailable('Camera')

  // 🌐 Fallback Web : input type="file"
  if (!isNative || !hasCamera) {
    fileInput.value?.click()
    return
  }

  try {
    const img = await Camera.getPhoto({
      quality: 70,
      resultType: CameraResultType.Uri,
      source: CameraSource.Camera
    })

    photo.value = img.webPath ?? null
    lastAction.value = 'Photo capturée depuis la caméra.'
  } catch (error) {
    console.error(error)
    lastAction.value = 'Erreur lors de la prise de photo.'
  }
}

// 🌐 Récupération du fichier choisi en Web
function onFileChange(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (!file) return

  photo.value = URL.createObjectURL(file)
  lastAction.value = 'Photo chargée depuis un fichier (fallback Web).'
}

// 📳 Haptique : natif ➜ vibration, Web ➜ message
async function vibrate() {
  const hasHaptics = Capacitor.isPluginAvailable('Haptics')

  if (!hasHaptics) {
    // Fallback simple pour le Web
    alert('Vibration simulée (Haptics non disponible sur cette plateforme).')
    lastAction.value = 'Vibration simulée (Web).'
    return
  }

  try {
    await Haptics.impact({ style: ImpactStyle.Medium })
    lastAction.value = 'Vibration effectuée.'
  } catch (error) {
    console.error(error)
    lastAction.value = 'Erreur lors de l’utilisation du Haptics.'
  }
}

// 🌐🔌 Network : fonctionne Web + natif
async function checkNetwork() {
  try {
    const status = await Network.getStatus()
    isOnline.value = status.connected
    networkStatus.value = status.connected
        ? 'En ligne (vérification manuelle)'
        : 'Hors ligne (vérification manuelle)'

    toastMessage.value = status.connected
        ? '✅ Vous êtes en ligne'
        : '⚠️ Vous êtes hors ligne'
    showToast.value = true

    lastAction.value = 'Statut réseau mis à jour.'
  } catch (error) {
    console.error(error)
    lastAction.value = 'Erreur lors de la récupération du statut réseau.'
  }
}

// Écouter les changements réseau (toast automatique)
let networkListener: { remove: () => Promise<void> } | null = null

onMounted(async () => {
  try {
    networkListener = await Network.addListener('networkStatusChange', status => {
      isOnline.value = status.connected
      networkStatus.value = status.connected
          ? 'En ligne (événement réseau)'
          : 'Hors ligne (événement réseau)'

      toastMessage.value = status.connected
          ? '✅ Connexion restaurée'
          : '⚠️ Connexion perdue'
      showToast.value = true
    })
  } catch (error) {
    console.error('Erreur lors de l’enregistrement du listener réseau', error)
  }
})

onUnmounted(async () => {
  if (networkListener) {
    await networkListener.remove()
    networkListener = null
  }
})

// 🔑 Preferences : fonctionne Web + natif
async function savePref() {
  try {
    await Preferences.set({
      key: 'demo-pref',
      value: 'hello-from-capacitor'
    })

    const res = await Preferences.get({ key: 'demo-pref' })
    prefValue.value = res.value ?? null
    lastAction.value = 'Préférence sauvegardée et relue.'
  } catch (error) {
    console.error(error)
    lastAction.value = 'Erreur lors de la sauvegarde/lecture des préférences.'
  }
}
</script>

<style scoped>
.preview {
  width: 100%;
  margin-top: 16px;
  border-radius: 12px;
  object-fit: cover;
}

.hidden-input {
  display: none;
}
</style>
