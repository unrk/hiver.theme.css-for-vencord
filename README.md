# Hivertyle

Thème CSS personnalisé pour Discord, conçu pour les clients compatibles avec les thèmes Vencord/Equicord. La compatibilité avec Lightcord dépend de son système de chargement des thèmes.

## Fonctionnalités

- Coins carrés pour de nombreux éléments : salons, messages, panneaux, badges de serveur, aperçus de fichiers et boutons de la zone de saisie.
- Contour de l’avatar coloré selon le statut en ligne, absent, occupé ou en streaming.
- Personnalisation des profils, des bulles de statut et des boutons d’action.
- Masquage de certains éléments décoratifs et du bouton « Send a Gift » dans la zone de saisie.
- Suppression de l’anneau d’appel sortant autour de l’avatar.

## Installation

1. Place `hiver-felix-core.theme.css` dans le dossier de thèmes CSS de ton client.
2. Active le thème dans le gestionnaire de thèmes du client.
3. Après avoir modifié le CSS, enregistre le fichier puis recharge le thème ou le client si les changements ne s’appliquent pas immédiatement.

## Modifier les couleurs

Les couleurs personnalisables sont regroupées dans le bloc `:root`, en haut de `hiver-felix-core.theme.css`. Change la valeur à droite de la variable voulue. Les formats hexadécimaux (`#RRGGBB`) et `rgba()` sont acceptés.

### Accents et éléments d’interface

| Variable | Élément |
| --- | --- |
| `--selected-chat-outline-color` | Contour du salon sélectionné |
| `--chat-input-outline-color` | Contour de la zone de saisie |
| `--favorite-icon-color` | Icône des favoris |
| `--close-button-color` | Icône de fermeture |
| `--folder-icon-color` | Icône des dossiers |
| `--folder-hover-color` | Fond au survol des dossiers |
| `--discord-logo-color` | Icône du bouton d’accueil Discord |
| `--discord-logo-background-color` | Fond du bouton d’accueil |
| `--discord-logo-background-hover-color` | Fond de ce bouton au survol |

`--chat-input-outline-color` reprend par défaut `--selected-chat-outline-color`. Tu peux lui donner une valeur distincte si tu veux une couleur différente pour la zone de saisie.

### Avatars et statuts

| Variable | Élément |
| --- | --- |
| `--profile-avatar-outline-color` | Couleur de contour par défaut |
| `--profile-status-online-color` | Statut en ligne |
| `--profile-status-idle-color` | Statut absent |
| `--profile-status-dnd-color` | Statut ne pas déranger |
| `--profile-status-streaming-color` | Statut en streaming |
| `--profile-status-offline-color` | Statut hors ligne |
| `--profile-avatar-outline-outside-opacity` | Opacité du contour extérieur |
| `--profile-avatar-outline-inside-opacity` | Opacité du contour intérieur |
| `--profile-avatar-outline-profile-outside-size` | Épaisseur extérieure dans le profil |
| `--profile-avatar-outline-profile-inside-size` | Épaisseur intérieure dans le profil |
| `--profile-avatar-outline-popout-outside-size` | Épaisseur extérieure dans les popouts |
| `--profile-avatar-outline-popout-inside-size` | Épaisseur intérieure dans les popouts |

Les opacités se règlent en pourcentage, par exemple `40%`. Les épaisseurs se règlent en pixels, par exemple `2px`. Les couleurs de statut remplacent automatiquement la couleur de contour par défaut lorsqu’un statut est détecté.

### Profils et boutons

| Variable | Élément |
| --- | --- |
| `--nitro-profile-primary-color` | Couleur principale du profil |
| `--nitro-profile-secondary-color` | Couleur secondaire du profil |
| `--nitro-profile-body-color` | Fond du profil |
| `--nitro-profile-button-color` | Bouton du profil |
| `--nitro-profile-text-color` | Texte du thème de profil |
| `--profile-text-color` | Texte, champs et icônes de badges dans les profils |
| `--profile-status-bubble-background-color` | Fond de la bulle de statut |
| `--profile-status-bubble-text-color` | Texte de la bulle de statut |
| `--profile-status-bubble-shadow-color` | Ombre de la bulle de statut |
| `--profile-action-button-background-color` | Fond des boutons d’action |
| `--profile-action-button-icon-color` | Icônes des boutons d’action |
| `--profile-action-button-hover-background-color` | Fond au survol |
| `--profile-action-button-hover-icon-color` | Icônes au survol |

Les couleurs de fond et de texte de la bulle de statut reprennent par défaut celles du thème de profil. Tu peux modifier leurs variables directement pour les dissocier.

### Exemple

Pour appliquer un accent rose cohérent, modifie ces valeurs dans le bloc `:root` :

```css
--selected-chat-outline-color: #ff79c6;
--chat-input-outline-color: var(--selected-chat-outline-color);
--favorite-icon-color: #ff79c6;
--close-button-color: #ff79c6;
```

## Notes de maintenance

Discord change régulièrement les noms de ses classes internes. Si une règle cesse de fonctionner après une mise à jour, vérifie la classe de l’élément dans l’inspecteur du client avant de modifier le sélecteur.

Le thème regroupe plusieurs sélecteurs et utilise quelques sélecteurs d’attribut ou `:has()` sur des éléments ciblés. Si tu rencontres un ralentissement, désactive les blocs facultatifs un par un pour identifier la règle concernée.
