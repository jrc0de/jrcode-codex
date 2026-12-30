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

Les _props_ permettent à un parent de transmettre des données à un enfant. Les _slots_ lui permettent de transmettre un morceau de template. Dans le schéma suivant, `FancyButton` est l'enfant, utilisé par un composant parent. Le parent écrit le contenu à transmettre entre les balises du composant. L'enfant indique avec `<slot>` où l'insérer.

![Les slots](/vue/slots1.png)

::: tip Astuce
Un contenu facultatif, placé entre les balises `slot` de l'enfant, sert de valeur par défaut si le parent ne transmet rien.
:::

## Les slots nommés

Un composant peut avoir plusieurs emplacements. Pour les distinguer, on leur donne un nom. Celui qui n'en a pas est le _slot_ par défaut : son nom est en réalité `default`. Le parent indique quel _slot_ remplir avec la directive `v-slot`, placée sur une balise `<template>`. La syntaxe `#header` est le raccourci de `v-slot:header`. Pour le _slot_ par défaut, cette désignation est facultative, mais possible avec `v-slot:default`.

![Slots nommés](/vue/slots2.png)

## Les slots conditionnels

Il arrive qu'un élément qui entoure un _slot_ ne doive apparaître que si le parent a rempli ce _slot_. Sans précaution, l'enfant affiche une balise vide, qui garde ses marges, ses bordures ou son fond. Dans le template, l'objet `$slots` contient les _slots_ transmis par le parent. On le combine avec `v-if`.

```vue
<!-- BaseCard.vue (enfant) -->
<template>
   <div class="card">
      <header v-if="$slots.header" class="card-header">
         <slot name="header" />
      </header>

      <div class="card-body">
         <slot />
      </div>

      <footer v-if="$slots.footer" class="card-footer">
         <slot name="footer" />
      </footer>
   </div>
</template>
```

```vue-html
<!-- App.vue (parent) : pas de footer, donc pas de balise <footer> -->
<BaseCard>
   <template #header>
      <h2>Mon titre</h2>
   </template>
   <p>Le contenu principal.</p>
</BaseCard>
```

## Les scoped slots

Le contenu d'un _slot_ est écrit dans le parent : il n'a donc pas accès aux données de l'enfant. Il arrive pourtant que le parent en ait besoin pour les afficher à sa façon. L'enfant les transmet en ajoutant des attributs sur `<slot>`. Le parent les récupère avec `v-slot`. On parle alors de _scoped slot_. Dans le schéma suivant, l'enfant transmet `text` et `count`, que le parent reçoit dans `receivedProps`.

![Scoped slots](/vue/slots3.svg)

::: tip Attention
Si le parent utilise aussi un _slot_ nommé, le `v-slot` du _slot_ par défaut doit être placé sur sa propre balise `<template>`, et non sur le composant.
:::
