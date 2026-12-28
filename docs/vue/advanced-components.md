# Les composants avancés

## Enregistrement local

Pour qu'un composant soit utilisable dans un template, Vue doit savoir à quoi correspond sa balise. C'est ce qu'on appelle l'_enregistrement_ du composant. L'import dans le `script setup` suffit à l'enregistrer localement. Il n'est alors disponible que dans le fichier qui l'importe.

```vue
<template>
   <ButtonCounter />
</template>

<script setup>
import ButtonCounter from "./components/ButtonCounter.vue"
</script>
```

::: tip Astuce
Par défaut, préférer l'enregistrement local et réserver l'enregistrement global aux composants génériques utilisés un peu partout.
:::

## Enregistrement global

On enregistre le composant une seule fois, dans `main.js`, avec la méthode `app.component()`. Elle reçoit deux arguments : le nom de la balise et le composant. Celui-ci est ensuite utilisable dans tous les templates de l'application, sans import. Cela évite de répéter les mêmes imports, mais un composant inutilisé reste dans le _bundle_ (pas de _tree-shaking_) et tous les noms partagent le même espace, avec un risque de conflit.

```js
import { createApp } from "vue"
import App from "./App.vue"
import BaseButton from "./components/BaseButton.vue"

const app = createApp(App)

app.component("BaseButton", BaseButton)

app.mount("#app")
```

::: tip Attention
L'enregistrement doit se faire entre `createApp()` et `app.mount()`.
:::

## Style scoped

Par défaut, les règles d'un bloc `<style>` sont globales : elles peuvent toucher tous les composants de l'application. Avec l'attribut `scoped`, elles ne s'appliquent qu'au composant courant.

```vue
<template>
   <button class="btn">Valider</button>
</template>

<style scoped>
.btn {
   background: seagreen;
   color: white;
}
</style>
```

::: tip Attention
`scoped` n'isole pas complètement le composant : les styles globaux continuent de s'y appliquer.
:::

## Les slots

Les _props_ permettent à un parent de transmettre des données à un enfant. Les _slots_ lui permettent de transmettre un morceau de template. Dans l'exemple suivant, `BaseButton` est l'enfant et `App` est le parent qui l'utilise. Le parent écrit le contenu à transmettre entre les balises du composant. L'enfant indique avec `<slot>` où insérer ce contenu. « Valider » est le contenu par défaut.

```vue
<!-- App.vue (parent) -->
<BaseButton />
<BaseButton>Supprimer</BaseButton>
```

```vue
<!-- BaseButton.vue (enfant) -->
<template>
   <button class="btn">
      <slot>Valider</slot>
   </button>
</template>
```

## Slots nommés

Un composant peut avoir plusieurs emplacements. Pour les distinguer, on leur donne un nom et l'emplacement sans nom est le _slot_ par défaut. Le parent indique quel _slot_ remplir avec la directive `v-slot`, placée sur une balise `<template>`. La syntaxe `#header` est le raccourci de `v-slot:header`.

```vue
<!-- App.vue (parent) -->
<BaseCard>
   <template v-slot:header>
      <h2>Mon titre</h2>
   </template>
   <p>Le corps de la carte.</p>
</BaseCard>
```

```vue
<!-- BaseCard.vue (enfant) -->
<template>
   <article class="card">
      <header><slot name="header" /></header>
      <main><slot /></main>
   </article>
</template>
```
