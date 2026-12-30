# Nu Dem — Front-end (Réservation de billets d'avion)

Interface web de **Nu Dem**, une application de recherche et de réservation de billets d'avion réalisée lors de mon stage chez **Volkeno (Dakar)**.

> **API Back-end associée** : [Nu-dem-Back](https://github.com/mbackeabdoul/Nu-dem-Back)

## Fonctionnalités

- **Recherche & réservation de vols** : sélection des aéroports, dates et passagers avec formulaires validés (`react-hook-form`, `react-select`).
- **Génération du billet en PDF & QR code** : téléchargement du billet généré côté client (`jspdf`, `qrcode.react`).
- **Authentification utilisateur** : inscription, connexion et contexte de session (`src/Auth`, `src/AuthContext.jsx`).
- **Notifications & navigation fluide** : alertes instantanées (`react-hot-toast`, `react-toastify`) et routage React Router.

## Stack technique

- **Front-end** : React 19, Vite, Tailwind CSS 4, React Router 7
- **Formulaires & API** : Axios, React Hook Form, React Select
- **Billets & UI** : jsPDF, QR Code React, FontAwesome

## Installation locale

```bash
git clone https://github.com/mbackeabdoul/Nu-dem-front.git
cd Nu-dem-front
npm install
npm run dev
```

## Scripts

```bash
npm run dev       # Démarrage en développement
npm run build     # Build de production (compatible Netlify via netlify.toml)
npm run lint      # Vérification ESLint
npm run preview   # Aperçu du build
```

## Auteur

**Abdoul Khoudoss Mbacké** — [Portfolio](https://abdoulkhoudoss.netlify.app) · [LinkedIn](https://www.linkedin.com/in/abdou-khoudoss-mbacke-bb7746185/)
