# 🎵 Neural_Lofi — Challenge DevChallenges

> **Créez un générateur de musique Lo-Fi propulsé par l'Intelligence Artificielle**

[![DevChallenges](https://img.shields.io/badge/DevChallenges-WEEK--49-blueviolet?style=for-the-badge)](https://devchallenges.yoandev.co/) [![Niveau](https://img.shields.io/badge/Niveau-Difficile-red?style=for-the-badge)]() [![Stack](https://img.shields.io/badge/Stack-Libre-green?style=for-the-badge)]()

---

## 🚀 Le Concept

Vous avez accès aux **spécifications fonctionnelles complètes** d'une application web : **Neural_Lofi**, un générateur de musique Lo-Fi propulsé par l'IA.

Votre mission ? **Implémenter l'application de A à Z** en respectant les specs fournies.

**Stack libre** : Symfony, Laravel, Express, Next.js, Astro, Go, Rust... À vous de choisir !

---

## 🎯 L'Objectif du Challenge

Développer une application web fonctionnelle qui permet de :

- 🎵 **Générer de la musique Lo-Fi** via l'API MusicGPT
- 🎨 **Choisir un style musical** parmi 5 ambiances (Classic, Indian, African, Asian, Latino)
- 🔊 **Ajouter des textures sonores** (Rain, Vinyl, City, Typing)
- 📚 **Consulter une bibliothèque** des morceaux générés
- ▶️ **Écouter les morceaux** avec un lecteur audio avancé (crossfade, visualisation)

---

## 📋 Ressources Fournies

| Fichier | Description |
|---------|-------------|
| [`spec.md`](./spec.md) | 📖 **Spécifications fonctionnelles complètes** — Votre bible ! |
| [`prompt.md`](./prompt.md) | 💡 Exemple de prompt IA pour générer une maquette HTML/CSS/JS |

> 💡 Le fichier `prompt.md` est un **bonus** : vous pouvez l'utiliser avec une IA (Gemini, Claude, GPT...) pour générer rapidement une maquette et démarrer plus vite !

---

## 📖 Ce que contiennent les Specs

Les spécifications détaillent **tout ce dont vous avez besoin** :

### Architecture
- ✅ Approche **stateless sans base de données**
- ✅ Persistance via le **système de fichiers**
- ✅ Convention de nommage des fichiers générés

### Fonctionnalités
- ✅ **5 styles musicaux** avec leurs prompts IA
- ✅ **4 textures sonores** optionnelles
- ✅ **Suivi en temps réel** de la génération (ETA, polling)
- ✅ **Bibliothèque dynamique** (scan du filesystem)
- ✅ **Lecteur audio avancé** (crossfade, visualisation)

### API
- ✅ Endpoints détaillés (`/api/generate`, `/api/status`, `/api/library`)
- ✅ Payloads request/response
- ✅ Workflow d'intégration MusicGPT

### Design
- ✅ Esthétique **cyberpunk/neural**
- ✅ Layout et wireframes
- ✅ Responsive design

---

## 🔌 API MusicGPT

L'application utilise l'API [MusicGPT](https://musicgpt.com/api) pour la génération musicale.

**Options d'intégration :**

| Stack | Solution |
|-------|----------|
| **Symfony** | `composer require yoanbernabeu/music-gpt-bundle` |
| **Autres** | Implémenter l'API directement via [musicgpt.com/api](https://musicgpt.com/api) |

> ⚠️ **Note** : Une clé API MusicGPT est nécessaire. Des crédits gratuits sont disponibles pour tester.

---

## ⭐ Critères d'évaluation

> En vrai, y'a aucun critère d'évaluation. C'est un challenge open source, donc vous pouvez faire ce que vous voulez, et surtout amusez-vous !

| Critère | Description |
|---------|-------------|
| **Respect des specs** | L'application suit les spécifications fournies |
| **Fonctionnalités** | Génération, bibliothèque et lecteur fonctionnels |
| **Design** | Interface soignée, respectant l'esthétique cyberpunk |
| **UX** | Expérience utilisateur fluide et intuitive |
| **Code** | Qualité, lisibilité et organisation du code |
| **Bonus** | Fonctionnalités supplémentaires, créativité |

---

## 🏁 Comment participer ?

1. 📖 **Lisez** attentivement les [spécifications](./spec.md)
2. 💻 **Développez** votre application (stack libre !)
3. 🚀 **Déployez** votre projet (optionnel mais recommandé, ou petite vidéo de démonstration)
4. 📝 **Soumettez** votre solution sur le site [DevChallenges](https://devchallenges.yoandev.co/) (C'est GRATUIT et SANS inscription)

---

## 💡 Tips

- 🎨 Utilisez le `prompt.md` avec une IA pour générer une maquette de départ
- 📁 Commencez par l'architecture fichiers avant l'intégration MusicGPT
- 🔄 Implémentez le polling de statut pour une bonne UX
- 🎵 Le Web Audio API est votre ami pour le crossfade et la visualisation

---

## 💬 Communauté

- 🌐 **Plateforme** : [devchallenges.yoandev.co](https://devchallenges.yoandev.co/)
- 💡 **Feedback** : Commentez les solutions des autres participants !
- 🤝 **Entraide** : Partagez vos tips et retours constructifs

---

<div align="center">

**Bonne chance et bon code ! 🚀**

*Challenge proposé par [YoanDev](https://github.com/yoanbernabeu) — DevChallenges Community*

</div>
