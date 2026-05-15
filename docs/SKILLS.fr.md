# Documentation des skills — FR

Toolbox personnel de skills Claude Code pour les projets React Native / Expo. Chaque skill suit le workflow **propose → confirme → écrit** : l'agent montre toujours le diff ou le plan, puis attend validation avant de modifier les fichiers.

Sommaire :
- [Tier 1 — Scaffolding & qualité](#tier-1--scaffolding--qualité)
- [Tier 2 — Helpers quotidiens](#tier-2--helpers-quotidiens)
- [Tier 3 — Performance (audits)](#tier-3--performance-audits)
- [Tier 3 — Performance (setup & scaffold)](#tier-3--performance-setup--scaffold)

---

## Tier 1 — Scaffolding & qualité

### `/sorono-feature-scaffold`

**Ce qu'il fait** : crée un dossier `features/<name>/` complet selon l'architecture pragmatique-atomique — hook orchestrateur, écran, types Zod, squelette de test, exports `index.ts`.

**Pourquoi** : standardise la structure des features sur tout le projet. Les juniors écrivent du code prévisible, les seniors retrouvent leurs repères dans n'importe quel module. Un appel = un module conforme à l'archi, zéro discussion sur "où mettre quoi".

**Quand l'invoquer** : "Crée une feature login", "Scaffold la feature transactions", "Ajoute un module onboarding".

---

### `/sorono-api-endpoint`

**Ce qu'il fait** : ajoute un endpoint typé dans `services/api/<domain>.ts` avec un schéma Zod à la frontière et un handler MSW associé pour les tests.

**Pourquoi** : impose la règle "Zod parse à toute frontière réseau". Les juniors ne peuvent pas faire `fetch().then(r => r.json() as MyType)` — il faut passer par le schéma. Les tests démarrent avec un mock prêt à l'emploi.

**Quand l'invoquer** : "Ajoute l'endpoint POST /auth/otp", "Wire le service pour récupérer les transactions", "Crée la route /users/me".

---

### `/sorono-spec-parse`

**Ce qu'il fait** : lit un PDF ou un markdown de spec produit (Notion, Confluence) et en extrait une checklist développeur structurée — écrans, hooks, services, états d'erreur, critères d'acceptation.

**Pourquoi** : transforme une spec narrative en backlog actionnable sans relire trois fois le document. Permet de chiffrer une feature et de la découper en tickets directement.

**Quand l'invoquer** : "Parse cette spec Notion", "Sors la checklist depuis ce PDF", "Découpe en tickets cette doc".

---

### `/sorono-mobile-security-review`

**Ce qu'il fait** : audit en lecture seule d'un diff ou d'un ensemble de fichiers pour les erreurs de sécurité mobile classiques — PII dans les logs, `fetch` direct dans `features/`, validation Zod manquante, données sensibles dans un storage non-sécurisé, cert pinning désactivé, secrets hardcodés.

**Pourquoi** : les apps fintech / banque ont des exigences réglementaires (RGPD, MASVS L2). Un oubli `console.log(user)` qui leak des données peut coûter cher. Ce skill catch les erreurs systématiquement avant merge.

**Quand l'invoquer** : "Review sécu de ce PR", "Audit avant merge", "Check les leaks PII".

---

### `/sorono-i18n-extract`

**Ce qu'il fait** : détecte les chaînes hardcodées dans le JSX (texte, placeholders, labels d'accessibilité) et les remplace par `t('namespace:key')`, puis met à jour les fichiers de locale.

**Pourquoi** : la traduction se rajoute toujours en retard, et à la main on oublie 30 % des strings. Mieux vaut un skill qui scanne et propose un diff complet que de chercher manuellement.

**Quand l'invoquer** : "Extract les i18n de cet écran", "Internationalise ce composant", "Retire les strings hardcodées".

---

## Tier 2 — Helpers quotidiens

### `/sorono-component-create`

**Ce qu'il fait** : crée un composant UI "dumb" dans `components/<category>/` avec Props typés, classes NativeWind, accessibilité de base, et un squelette de test optionnel.

**Pourquoi** : impose la séparation composants UI / features. Un composant ne sait pas d'où viennent ses props, ne fait pas d'appel API. Le skill empêche de glisser des dépendances vers `features/` ou `services/`.

**Quand l'invoquer** : "Crée un composant Button", "Ajoute un input EmailField", "Scaffold un Toast".

---

### `/sorono-pr-checklist`

**Ce qu'il fait** : génère une description de PR structurée avec la checklist qualité / sécurité / UX / tests / process pour un projet RN / Expo, en pré-cochant ce qui est vérifiable depuis le diff.

**Pourquoi** : standardise les PR, évite les "ça compile, je merge". Force à se poser les bonnes questions (loading state, message d'erreur traduit, hit target ≥ 44pt) avant la review.

**Quand l'invoquer** : "Prépare la description du PR", "Génère le body de la PR", "Je vais ouvrir une PR".

---

### `/sorono-test-generate`

**Ce qu'il fait** : génère un test Jest pour un hook, un composant, un service ou une fonction pure, en utilisant `@testing-library/react-native` et MSW pour les mocks API.

**Pourquoi** : un test bien démarré finit par exister. Un test à écrire from scratch ne se fait jamais. Le skill produit un squelette de tests passants avec les bons imports et les patterns standards du projet.

**Quand l'invoquer** : "Génère un test pour useLogin", "Écris un test pour ce composant", "Scaffold les tests de cette feature".

---

### `/sorono-archi-check`

**Ce qu'il fait** : vérifie en lecture seule qu'un fichier (ou un dossier, ou un diff) respecte les règles d'import de l'architecture pragmatique-atomique — `services/` ⊄ `features/`, pas de `fetch` direct dans `features/`, pas de logique métier dans `components/`, naming conventions.

**Pourquoi** : l'archi se dégrade par petits compromis quotidiens. Un check automatisé attrape les violations avant qu'elles deviennent un pattern qu'on doit refactorer plus tard.

**Quand l'invoquer** : "Archi-check sur features/auth", "Valide les imports de ce fichier", "Run archi check avant merge".

---

### `/sorono-msw-mock-from-zod`

**Ce qu'il fait** : génère un handler MSW depuis un schéma Zod existant, avec des données réalistes via `@faker-js/faker`.

**Pourquoi** : un mock cohérent avec le schéma de prod évite les "ça passe en test, ça casse en prod". Comme les données sont générées depuis le schéma, elles restent valides automatiquement quand le schéma évolue.

**Quand l'invoquer** : "Mock cet endpoint", "Génère les handlers MSW", "Crée une fake response depuis OtpResponseSchema".

---

## Tier 3 — Performance (audits)

Tous en lecture seule. Rapportent les findings sans toucher au code.

### `/sorono-perf-audit`

**Ce qu'il fait** : audit perf React Native / Expo sur un fichier, dossier ou diff PR. Détecte les tueurs de FPS — fonctions inline dans `renderItem`, deps `useEffect` instables, `React.memo` manquant, `console.log` oublié, props recréées à chaque render.

**Pourquoi** : 80 % du jank en RN vient de re-renders inutiles, pas de code natif lent. Ces patterns sont mécaniques à détecter et lourds à debug à la main avec le profiler.

**Quand l'invoquer** : "Audit perf sur features/home", "Pourquoi cette liste lagge ?", "Perf check avant ship".

---

### `/sorono-bundle-size-audit`

**Ce qu'il fait** : analyse le bundle JS, classe les deps tierces par poids, flag les imports suspects (moment complet, lodash entier, libs web-only) et propose des alternatives plus légères.

**Pourquoi** : chaque MB de bundle = TTI plus long sur Android entry-level. Beaucoup de devs ajoutent des deps sans réaliser leur coût. Un audit ponctuel évite que le bundle gonfle silencieusement.

**Quand l'invoquer** : "Audit du bundle size", "Pourquoi le bundle fait 4 MB ?", "Trouve les deps lourdes avant release".

---

### `/sorono-barrel-export-check`

**Ce qu'il fait** : détecte les barrel files (`index.ts` qui re-exportent en masse) qui forcent Metro à charger tout le dossier au moindre import et tuent le TTI.

**Pourquoi** : un `lib/index.ts` qui réexporte 14 fichiers fait charger ces 14 fichiers (et leurs transitives) au premier `import { foo } from "@/lib"`. Sur startup, ça cascade et peut ajouter des centaines de ms.

**Quand l'invoquer** : "Check les barrels", "Audit les index.ts", "Optimise le TTI".

---

### `/sorono-view-flatten-check`

**Ce qu'il fait** : détecte les chaînes de `<View>` imbriquées qui bloquent le View Flattening de Fabric. Excès de nesting = hiérarchie native gonflée, layout plus lent, plus de mémoire.

**Pourquoi** : Fabric (New Architecture) sait collapse les Views "décoratives" (juste pour padding/flex) au niveau natif — mais uniquement si elles n'ont pas de prop qui crée un layer (`backgroundColor`, `onLayout`, `pointerEvents`). Repérer les chaînes inutiles libère la perf gratuitement.

**Quand l'invoquer** : "Check le nesting de Views", "Audit la structure JSX", "Cet écran rame au scroll".

---

### `/sorono-memory-leak-hunt`

**Ce qu'il fait** : chasse les fuites mémoire JS classiques — listeners non cleanup, intervals/timeouts sans `clear`, subscriptions sans `unsubscribe`, refs qui retiennent des gros objets, closures capturées dans des structures long-lived.

**Pourquoi** : sur mobile, le budget mémoire est tendu. Une fuite invisible sur un MacBook 16 GB crash une 2 GB Android au bout de 10 min. Ces patterns sont systématiques mais faciles à manquer en review.

**Quand l'invoquer** : "Trouve les fuites mémoire", "RAM grandit à chaque navigation", "Audit avant release".

---

### `/sorono-rerender-check`

**Ce qu'il fait** : détecte les patterns de re-render inutiles — state global utilisé pour de la data locale, Context trop gros, rows de liste non mémoïsés, props qui changent d'identité à chaque render.

**Pourquoi** : un Provider qui produit un nouvel objet à chaque render fait re-render *tous* ses consumers. Un store Zustand qui mélange data haute et basse fréquence cascade des renders inutiles à chaque keystroke. Ces patterns sont locaux mais leurs effets sont globaux.

**Quand l'invoquer** : "Check les rerenders", "Trouve les bottlenecks de render", "Cet écran lagge quand je tape".

---

## Tier 3 — Performance (setup & scaffold)

Ces skills écrivent du code après confirmation.

### `/sorono-react-compiler-setup`

**Ce qu'il fait** : configure le React Compiler (`babel-plugin-react-compiler`) dans un projet Expo / RN. Le compiler mémoïse automatiquement composants, props et hooks au build-time — éliminant ~80 % des `useMemo` / `useCallback` / `React.memo` manuels. Installe aussi le plugin ESLint pour catcher les violations des Rules of React.

**Pourquoi** : la mémoïsation manuelle est verbose, error-prone, et oubliée 9 fois sur 10 par les juniors. Le compiler la fait pour eux, mieux. Active aussi un linter qui apprend les bonnes pratiques en flagant les violations.

**Quand l'invoquer** : "Active le React Compiler", "Setup le compiler", "Auto-mémoïse l'app".

---

### `/sorono-tti-markers`

**Ce qu'il fait** : instrumente le démarrage de l'app avec `react-native-performance` (`nativeAppStart`, `appCreationEnd`, `contentVisible`) pour mesurer le TTI de façon fiable. Si Sentry est installé, ship les mesures en RUM.

**Pourquoi** : "l'app boote en 2 s" ne veut rien dire sans markers — cold start, warm start et prewarm donnent des chiffres complètement différents. Sans instrumentation, on ne sait pas si un changement améliore ou régresse le TTI.

**Quand l'invoquer** : "Mesure le TTI", "Instrumente le startup", "Track le boot time dans Sentry".

---

### `/sorono-flashlist-convert`

**Ce qu'il fait** : convertit un `FlatList` / `SectionList` en `FlashList` (Shopify) avec `estimatedItemSize` correct, `keyExtractor` stable, `renderItem` mémoïsé et le recycling configuré proprement.

**Pourquoi** : FlashList recycle les cells comme RecyclerView/UICollectionView au lieu de mount/unmount. Sur les longues listes, gain FPS x2 à x3, mémoire qui reste plate. Mais mal configuré (mauvais `estimatedItemSize`, `keyExtractor={index}`), c'est pire que FlatList. Le skill évite les pièges.

**Quand l'invoquer** : "Convertis cette liste en FlashList", "Remplace FlatList par FlashList", "Optimise cette liste".

---

### `/sorono-reanimated-animation`

**Ce qu'il fait** : scaffold une animation haute perf avec Reanimated 4. Toute la logique d'animation tourne dans des worklets sur le thread UI — jamais sur le thread JS. Templates fournis : entrée (mount), feedback press, geste (swipe), continu (pulse), transition de valeur.

**Pourquoi** : l'API `Animated` standard de RN drive les animations depuis le thread JS — si le thread est busy (fetch, render), l'animation stutter. Reanimated tourne sur le thread UI, indépendant : reste à 60/120 FPS même sous charge.

**Quand l'invoquer** : "Anime ce bouton", "Ajoute une entrée slide-up", "Scaffold un swipe Reanimated".

---

### `/sorono-uncontrolled-form`

**Ce qu'il fait** : convertit un `TextInput` contrôlé (state à chaque keystroke) en uncontrolled basé sur refs — éliminant les re-renders pendant la frappe. Pour inputs perf-critiques : PIN, OTP, champs tapés vite, gros formulaires.

**Pourquoi** : sur Android entry-level, un `useState` qui déclenche un render à chaque keystroke peut faire passer la frappe de 60 FPS à 20 FPS. Stocker la valeur dans une ref et la lire au submit/blur libère le thread JS.

**Quand l'invoquer** : "Rends ce form uncontrolled", "Stoppe les rerenders à la frappe", "Optimise ce PinInput".

---

## Conventions communes

- **Lecture seule par défaut** pour les skills d'audit : ils rapportent, ils ne corrigent pas. Si tu veux les corrections, c'est une demande séparée.
- **Propose → confirme → écrit** pour les skills qui touchent au code : aucun fichier modifié sans validation.
- **Architecture pragmatique-atomique** : `app/`, `components/`, `features/`, `services/`, `stores/`, `hooks/`, `lib/`, `styles/`, `types/`, `i18n/`. SOLID light : SRP + DIP uniquement.
- **Stack par défaut** : Expo SDK récent, TanStack Query, Zustand, Zod, fetch natif, NativeWind, Jest + RTL + MSW.
